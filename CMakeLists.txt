cmake_minimum_required(VERSION 3.16)
project(civnet_recomp C)

set(CMAKE_C_STANDARD 11)

# pcrecomp supplies the Win16 host runtime (runtime/win16) and the tools that
# generate work/. Default: the checkout next to this one.
set(PCRECOMP_DIR "${CMAKE_SOURCE_DIR}/../pcrecomp" CACHE PATH "pcrecomp checkout")
set(WIN16_RT "${PCRECOMP_DIR}/runtime/win16")
# Your own copy of the game: the installed files with the CD's folders merged in.
set(GAME_DATA_DIR "${CMAKE_SOURCE_DIR}/game" CACHE PATH "CivNet data")

# NOT an optimization preference — a correctness requirement. The lifter turns
# every intra-segment jump into `target(cpu); return;`, so a guest loop spanning
# lifted-function boundaries is host recursion. Only sibling-call optimization
# (-O2) turns it back into a loop; at -O0 the palette inverse-table build
# (4096*256 iterations) blows any host stack.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_C_FLAGS MATCHES "-O")
    # -g1: function names + line tables only, so addr2line can symbolize the
    # host backtrace that stands in for the guest call stack.
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O2 -g1")
endif()

# Lifted sources, generated into work/ by tools/relift.py. Never committed.
set(WORK_DIR "${CMAKE_SOURCE_DIR}/work" CACHE PATH "generated tree")
file(GLOB SEGMENT_SOURCES CONFIGURE_DEPENDS "${WORK_DIR}/src/*.c")
if(NOT SEGMENT_SOURCES)
    message(FATAL_ERROR "No lifted sources in ${WORK_DIR}/src. Run: python tools/relift.py")
endif()

include_directories("${WORK_DIR}/runtime" "${WIN16_RT}" "${WIN16_RT}/host")
# Timer callbacks arrive at lifted function entries and loop back-edges (runtime/civnet.c).
add_compile_definitions(RECOMP_IRQ)

add_library(civnet_segments STATIC ${SEGMENT_SOURCES})
target_compile_options(civnet_segments PRIVATE
    -Wall
    -Wno-unused-variable
    -Wno-unused-label
    -Wno-unused-but-set-variable
    -Wno-unused-function
)

# Win16 API shims (KERNEL/USER/GDI/SOSLIB03/WING -> Win32), from pcrecomp,
# plus the handful of facts about CivNet they need (runtime/civnet.c).
file(GLOB RUNTIME_SOURCES CONFIGURE_DEPENDS "${WIN16_RT}/host/*.c")
list(FILTER RUNTIME_SOURCES EXCLUDE REGEX "/main\\.c$")
add_library(civnet_runtime STATIC ${RUNTIME_SOURCES} runtime/civnet.c
    "${WIN16_RT}/present/win16_present.c"
    "${WIN16_RT}/cdaudio/win16_cdaudio.c"      # the CD music, from a BIN/CUE
    "${PCRECOMP_DIR}/runtime/native32/mcicd32.c" "${PCRECOMP_DIR}/runtime/cdda/cdda.c")
target_include_directories(civnet_runtime PRIVATE "${WIN16_RT}/present" "${WIN16_RT}/cdaudio" "${PCRECOMP_DIR}/runtime")
set_source_files_properties("${PCRECOMP_DIR}/runtime/native32/mcicd32.c" "${WIN16_RT}/cdaudio/win16_cdaudio.c"
    PROPERTIES INCLUDE_DIRECTORIES "${PCRECOMP_DIR}/runtime/recomp32")
include("${PCRECOMP_DIR}/cmake/pcrecomp_present.cmake")
pcrecomp_present(civnet_runtime)
if(CIVNET_TRACE)
    target_compile_definitions(civnet_runtime PRIVATE RECOMP_TRACE_WIN16)
endif()
target_compile_definitions(civnet_runtime PRIVATE
    RECOMP_GAME_DIR="${CMAKE_SOURCE_DIR}/game"
    RECOMP_DATA_DIR="${GAME_DATA_DIR}"
    RECOMP_WIN_INI="${CMAKE_SOURCE_DIR}/runtime/win_ini.ini")

add_executable(civnet "${WIN16_RT}/host/main.c")
target_compile_definitions(civnet PRIVATE
    RECOMP_IMAGE_PATH="${WORK_DIR}/mem_image.bin")
target_link_libraries(civnet civnet_segments civnet_runtime civnet_segments m user32 gdi32 winmm)
# Lifted frames are far fatter than the 16-bit originals; the engine's C++
# construction recurses deep enough to blow the 1 MB default host stack.
# No ASLR: runtime addresses == file VAs, so backtrace output can be pasted
# straight into addr2line.
target_link_options(civnet PRIVATE -Wl,--stack,268435456
                                 -Wl,--disable-dynamicbase
                                 -Wl,--disable-high-entropy-va)
