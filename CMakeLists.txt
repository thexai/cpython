cmake_minimum_required(VERSION 3.15)

project(python VERSION 3.16.0 LANGUAGES C CXX)

find_package(zlib NO_MODULE REQUIRED)
find_package(expat NO_MODULE REQUIRED)
find_package(openssl NO_MODULE REQUIRED)
find_package(bzip2 NO_MODULE REQUIRED)
find_package(libffi NO_MODULE REQUIRED)
find_package(liblzma NO_MODULE REQUIRED)
find_package(sqlite3 NO_MODULE REQUIRED)
find_package(zstd NO_MODULE REQUIRED)

if(POLICY CMP0135)
  set(CMAKE_POLICY_DEFAULT_CMP0135 NEW)
  cmake_policy(SET CMP0135 NEW)
endif()

include(FetchContent)
FetchContent_Declare(
  mpdecimal
  URL https://www.bytereef.org/software/mpdecimal/releases/mpdecimal-4.0.0.tar.gz
  URL_HASH SHA256=942445c3245b22730fd41a67a7c5c231d11cb1b9936b9c0f76334fb7d0b4468c
)
FetchContent_MakeAvailable(mpdecimal)

include(CheckSymbolExists)

check_symbol_exists(_X86_ "Windows.h" _X86_)
check_symbol_exists(_AMD64_ "Windows.h" _AMD64_)
check_symbol_exists(_ARM64_ "Windows.h" _ARM64_)

if(_X86_)
   set(ARCH win32)
elseif(_AMD64_)
   set(ARCH x64)
elseif(_ARM64_)
   set(ARCH arm64)
else()
   set(ARCH unknown)
endif()

unset(_X86_)
unset(_AMD64_)
unset(_ARM64_)

set(PY_NUGET_VERSION 3.15.3)
file(MAKE_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/bin)
# Based on PCbuild\find_python.bat that allows us to cache to ${CMAKE_CURRENT_BINARY_DIR}/bin
add_custom_target(script.find_python
    COMMAND @Powershell "Invoke-WebRequest https://dist.nuget.org/win-x86-commandline/latest/nuget.exe -OutFile 'bin/nuget.exe'"
    COMMAND bin/nuget.exe install pythonx86 -Version ${PY_NUGET_VERSION} -OutputDirectory bin
  BYPRODUCTS
    bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe
)

add_custom_target(gen.frozen
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py importlib._bootstrap ${CMAKE_CURRENT_SOURCE_DIR}/Lib/importlib/_bootstrap.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/importlib._bootstrap.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py importlib._bootstrap_external ${CMAKE_CURRENT_SOURCE_DIR}/Lib/importlib/_bootstrap_external.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/importlib._bootstrap_external.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py zipimport ${CMAKE_CURRENT_SOURCE_DIR}/Lib/zipimport.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/zipimport.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py builtins ${CMAKE_CURRENT_SOURCE_DIR}/Lib/_pybuiltins.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/builtins.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py abc ${CMAKE_CURRENT_SOURCE_DIR}/Lib/abc.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/abc.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py codecs ${CMAKE_CURRENT_SOURCE_DIR}/Lib/codecs.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/codecs.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py io ${CMAKE_CURRENT_SOURCE_DIR}/Lib/io.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/io.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py _collections_abc ${CMAKE_CURRENT_SOURCE_DIR}/Lib/_collections_abc.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/_collections_abc.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py _sitebuiltins ${CMAKE_CURRENT_SOURCE_DIR}/Lib/_sitebuiltins.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/_sitebuiltins.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py genericpath ${CMAKE_CURRENT_SOURCE_DIR}/Lib/genericpath.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/genericpath.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py ntpath ${CMAKE_CURRENT_SOURCE_DIR}/Lib/ntpath.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/ntpath.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py posixpath ${CMAKE_CURRENT_SOURCE_DIR}/Lib/posixpath.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/posixpath.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py os ${CMAKE_CURRENT_SOURCE_DIR}/Lib/os.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/os.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py site ${CMAKE_CURRENT_SOURCE_DIR}/Lib/site.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/site.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py stat ${CMAKE_CURRENT_SOURCE_DIR}/Lib/stat.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/stat.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py linecache ${CMAKE_CURRENT_SOURCE_DIR}/Lib/linecache.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/linecache.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py importlib.util ${CMAKE_CURRENT_SOURCE_DIR}/Lib/importlib/util.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/importlib.util.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py importlib.machinery ${CMAKE_CURRENT_SOURCE_DIR}/Lib/importlib/machinery.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/importlib.machinery.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py runpy ${CMAKE_CURRENT_SOURCE_DIR}/Lib/runpy.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/runpy.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py __hello__ ${CMAKE_CURRENT_SOURCE_DIR}/Lib/__hello__.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__hello__.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py __phello__ ${CMAKE_CURRENT_SOURCE_DIR}/Lib/__phello__/__init__.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__phello__.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py __phello__.ham ${CMAKE_CURRENT_SOURCE_DIR}/Lib/__phello__/ham/__init__.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__phello__.ham.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py __phello__.ham.eggs ${CMAKE_CURRENT_SOURCE_DIR}/Lib/__phello__/ham/eggs.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__phello__.ham.eggs.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py __phello__.spam ${CMAKE_CURRENT_SOURCE_DIR}/Lib/__phello__/spam.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__phello__.spam.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py frozen_only ${CMAKE_CURRENT_SOURCE_DIR}/Tools/freeze/flag.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/frozen_only.h
    COMMAND bin/pythonx86.${PY_NUGET_VERSION}/tools/python.exe ${CMAKE_CURRENT_SOURCE_DIR}/Programs/_freeze_module.py getpath ${CMAKE_CURRENT_SOURCE_DIR}/Modules/getpath.py ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/getpath.h
  BYPRODUCTS
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/importlib._bootstrap.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/importlib._bootstrap_external.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/zipimport.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/builtins.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/abc.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/codecs.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/io.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/_collections_abc.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/_sitebuiltins.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/genericpath.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/ntpath.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/posixpath.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/os.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/site.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/stat.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/linecache.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/importlib.util.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/importlib.machinery.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/runpy.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__hello__.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__phello__.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__phello__.ham.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__phello__.ham.eggs.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/__phello__.spam.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/frozen_only.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Python/frozen_modules/getpath.h
)

#ReleaseLevelNumber  -   10 for alpha, 11 for beta, 12 for RC (gamma), and 15 for final
set(RELEASELEVELNUMBER 15)
set(RELEASESERIAL 0)

#MicroVersionNumber*1000 + ReleaseLevelNumber*10 + ReleaseSerial
math(EXPR FIELD3 "${PROJECT_VERSION_PATCH}*1000 + ${RELEASELEVELNUMBER}*10 + ${RELEASESERIAL}")
set(MS_DLL_ID "${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}")

set(CMAKE_C_FLAGS_DEBUG "/Zi /Ob0 /Od")
set(CMAKE_CXX_FLAGS_DEBUG "/Zi /Ob0 /Od")

set(python_headers
  Include/Python.h
  Include/abstract.h
  Include/audit.h
  Include/boolobject.h
  Include/bytearrayobject.h
  Include/bytesobject.h
  Include/ceval.h
  Include/codecs.h
  Include/compile.h
  Include/complexobject.h
  Include/critical_section.h
  Include/cpython/abstract.h
  Include/cpython/audit.h
  Include/cpython/bytearrayobject.h
  Include/cpython/bytesobject.h
  Include/cpython/cellobject.h
  Include/cpython/ceval.h
  Include/cpython/classobject.h
  Include/cpython/code.h
  Include/cpython/compile.h
  Include/cpython/complexobject.h
  Include/cpython/context.h
  Include/cpython/critical_section.h
  Include/cpython/descrobject.h
  Include/cpython/dictobject.h
  Include/cpython/fileobject.h
  Include/cpython/fileutils.h
  Include/cpython/floatobject.h
  Include/cpython/frameobject.h
  Include/cpython/funcobject.h
  Include/cpython/genobject.h
  Include/cpython/import.h
  Include/cpython/initconfig.h
  Include/cpython/listobject.h
  Include/cpython/pylock.h
  Include/cpython/longintrepr.h
  Include/cpython/longobject.h
  Include/cpython/marshal.h
  Include/cpython/memoryobject.h
  Include/cpython/methodobject.h
  Include/cpython/modsupport.h
  Include/cpython/monitoring.h
  Include/cpython/object.h
  Include/cpython/objimpl.h
  Include/cpython/odictobject.h
  Include/cpython/picklebufobject.h
  Include/cpython/pyatomic.h
  Include/cpython/pyatomic_msc.h
  Include/cpython/pyctype.h
  Include/cpython/pydebug.h
  Include/cpython/pyerrors.h
  Include/cpython/pyfpe.h
  Include/cpython/pyframe.h
  Include/cpython/pyhash.h
  Include/cpython/pylifecycle.h
  Include/cpython/pymem.h
  Include/cpython/pystate.h
  Include/cpython/pystats.h
  Include/cpython/pythonrun.h
  Include/cpython/pythread.h
  Include/cpython/sentinelobject.h
  Include/cpython/setobject.h
  Include/cpython/sliceobject.h
  Include/cpython/structseq.h
  Include/cpython/traceback.h
  Include/cpython/tracemalloc.h
  Include/cpython/tupleobject.h
  Include/cpython/unicodeobject.h
  Include/cpython/warnings.h
  Include/cpython/weakrefobject.h
  Include/datetime.h
  Include/descrobject.h
  Include/dictobject.h
  Include/dynamic_annotations.h
  Include/enumobject.h
  Include/errcode.h
  Include/fileobject.h
  Include/fileutils.h
  Include/floatobject.h
  Include/frameobject.h
  Include/import.h
  Include/internal/pycore_abstract.h
  Include/internal/pycore_asdl.h
  Include/internal/pycore_ast.h
  Include/internal/pycore_ast_state.h
  Include/internal/pycore_atexit.h
  Include/internal/pycore_audit.h
  Include/internal/pycore_backoff.h
  Include/internal/pycore_bitutils.h
  Include/internal/pycore_brc.h
  Include/internal/pycore_bytes_methods.h
  Include/internal/pycore_bytesobject.h
  Include/internal/pycore_call.h
  Include/internal/pycore_capsule.h
  Include/internal/pycore_cell.h
  Include/internal/pycore_ceval.h
  Include/internal/pycore_ceval_state.h
  Include/internal/pycore_code.h
  Include/internal/pycore_codecs.h
  Include/internal/pycore_compile.h
  Include/internal/pycore_complexobject.h
  Include/internal/pycore_condvar.h
  Include/internal/pycore_context.h
  Include/internal/pycore_critical_section.h
  Include/internal/pycore_crossinterp.h
  Include/internal/pycore_crossinterp_data_registry.h
  Include/internal/pycore_debug_offsets.h
  Include/internal/pycore_descrobject.h
  Include/internal/pycore_dict.h
  Include/internal/pycore_dict_state.h
  Include/internal/pycore_dtoa.h
  Include/internal/pycore_exceptions.h
  Include/internal/pycore_faulthandler.h
  Include/internal/pycore_fileutils.h
  Include/internal/pycore_fileutils_windows.h
  Include/internal/pycore_floatobject.h
  Include/internal/pycore_format.h
  Include/internal/pycore_frame.h
  Include/internal/pycore_freelist.h
  Include/internal/pycore_freelist_state.h
  Include/internal/pycore_function.h
  Include/internal/pycore_gc.h
  Include/internal/pycore_genobject.h
  Include/internal/pycore_getopt.h
  Include/internal/pycore_gil.h
  Include/internal/pycore_global_objects.h
  Include/internal/pycore_global_objects_fini_generated.h
  Include/internal/pycore_hamt.h
  Include/internal/pycore_hashtable.h
  Include/internal/pycore_import.h
  Include/internal/pycore_importdl.h
  Include/internal/pycore_index_pool.h
  Include/internal/pycore_initconfig.h
  Include/internal/pycore_instruction_sequence.h
  Include/internal/pycore_interp.h
  Include/internal/pycore_interp_structs.h
  Include/internal/pycore_interpframe.h
  Include/internal/pycore_interpframe_structs.h
  Include/internal/pycore_interpolation.h
  Include/internal/pycore_intrinsics.h
  Include/internal/pycore_jit.h
  Include/internal/pycore_lazyimportobject.h
  Include/internal/pycore_list.h
  Include/internal/pycore_llist.h
  Include/internal/pycore_lock.h
  Include/internal/pycore_long.h
  Include/internal/pycore_mmap.h
  Include/internal/pycore_modsupport.h
  Include/internal/pycore_moduleobject.h
  Include/internal/pycore_namespace.h
  Include/internal/pycore_object.h
  Include/internal/pycore_object_alloc.h
  Include/internal/pycore_object_deferred.h
  Include/internal/pycore_object_state.h
  Include/internal/pycore_obmalloc.h
  Include/internal/pycore_obmalloc_init.h
  Include/internal/pycore_optimizer.h
  Include/internal/pycore_parking_lot.h
  Include/internal/pycore_pathconfig.h
  Include/internal/pycore_pyarena.h
  Include/internal/pycore_pyatomic_ft_wrappers.h
  Include/internal/pycore_pyerrors.h
  Include/internal/pycore_pyhash.h
  Include/internal/pycore_pylifecycle.h
  Include/internal/pycore_pymem.h
  Include/internal/pycore_pymem_init.h
  Include/internal/pycore_pystate.h
  Include/internal/pycore_pystats.h
  Include/internal/pycore_pythonrun.h
  Include/internal/pycore_pythread.h
  Include/internal/pycore_qsbr.h
  Include/internal/pycore_range.h
  Include/internal/pycore_runtime.h
  Include/internal/pycore_runtime_init.h
  Include/internal/pycore_runtime_init_generated.h
  Include/internal/pycore_runtime_structs.h
  Include/internal/pycore_semaphore.h
  Include/internal/pycore_setobject.h
  Include/internal/pycore_signal.h
  Include/internal/pycore_sliceobject.h
  Include/internal/pycore_slots.h
  Include/internal/pycore_slots_generated.h
  Include/internal/pycore_stackref.h
  Include/internal/pycore_stats.h
  Include/internal/pycore_strhex.h
  Include/internal/pycore_structs.h
  Include/internal/pycore_structseq.h
  Include/internal/pycore_sysmodule.h
  Include/internal/pycore_symtable.h
  Include/internal/pycore_template.h
  Include/internal/pycore_time.h
  Include/internal/pycore_token.h
  Include/internal/pycore_traceback.h
  Include/internal/pycore_tracemalloc.h
  Include/internal/pycore_tstate.h
  Include/internal/pycore_tuple.h
  Include/internal/pycore_typedefs.h
  Include/internal/pycore_typeobject.h
  Include/internal/pycore_typevarobject.h
  Include/internal/pycore_ucnhash.h
  Include/internal/pycore_unionobject.h
  Include/internal/pycore_unicodectype.h
  Include/internal/pycore_unicodeobject.h
  Include/internal/pycore_unicodeobject_generated.h
  Include/internal/pycore_uniqueid.h
  Include/internal/pycore_warnings.h
  Include/internal/pycore_weakref.h
  Include/intrcheck.h
  Include/iterobject.h
  Include/listobject.h
  Include/longobject.h
  Include/marshal.h
  Include/memoryobject.h
  Include/methodobject.h
  Include/internal/mimalloc/mimalloc/atomic.h
  Include/internal/mimalloc/mimalloc/internal.h
  Include/internal/mimalloc/mimalloc/prim.h
  Include/internal/mimalloc/mimalloc/track.h
  Include/internal/mimalloc/mimalloc/types.h
  Include/internal/mimalloc/mimalloc.h
  Include/modsupport.h
  Include/moduleobject.h
  Include/object.h
  Include/objimpl.h
  Include/opcode.h
  Include/osdefs.h
  Include/osmodule.h
  Include/patchlevel.h
  Include/py_curses.h
  Include/pyabi.h
  Include/pyatomic.h
  Include/pybuffer.h
  Include/pycapsule.h
  Include/pyerrors.h
  Include/pyexpat.h
  Include/pyframe.h
  Include/pyhash.h
  Include/pylifecycle.h
  Include/pymacro.h
  Include/pymath.h
  Include/pymem.h
  Include/pyport.h
  Include/pystate.h
  Include/pystats.h
  Include/pystrcmp.h
  Include/pystrtod.h
  Include/pythonrun.h
  Include/pythread.h
  Include/pytypedefs.h
  Include/rangeobject.h
  Include/refcount.h
  Include/setobject.h
  Include/sliceobject.h
  Include/slots.h
  Include/slots_generated.h
  Include/structmember.h
  Include/structseq.h
  Include/sysmodule.h
  Include/traceback.h
  Include/tupleobject.h
  Include/unicodeobject.h
  Include/weakrefobject.h
  Modules/_math.h
  Modules/rotatingtree.h
  Modules/_io/_iomodule.h
  Modules/cjkcodecs/alg_jisx0201.h
  Modules/cjkcodecs/cjkcodecs.h
  Modules/cjkcodecs/emu_jisx0213_2000.h
  Modules/cjkcodecs/mappings_cn.h
  Modules/cjkcodecs/mappings_hk.h
  Modules/cjkcodecs/mappings_jisx0213_pair.h
  Modules/cjkcodecs/mappings_jp.h
  Modules/cjkcodecs/mappings_kr.h
  Modules/cjkcodecs/mappings_tw.h
  Modules/cjkcodecs/multibytecodec.h
  Objects/stringlib/count.h
  Objects/stringlib/fastsearch.h
  Objects/stringlib/find.h
  Objects/stringlib/partition.h
  Objects/stringlib/replace.h
  Objects/stringlib/split.h
  Objects/unicodetype_db.h
  Parser/lexer/state.h
  Parser/lexer/lexer_internal.h
  Parser/tokenizer/reader_internal.h
  Parser/tokenizer/reader.h
  Parser/tokenizer/types.h
  Parser/tokenizer/source.h
  Parser/tokenizer/helpers.h
  Parser/tokenizer/tokenizer.h
  Parser/string_parser.h
  Parser/pegen.h
  PC/errmap.h
  PC/pyconfig.h
  Python/condvar.h
  Python/stdlib_module_names.h
  Python/thread_nt.h
)

set(python_rc
  ${CMAKE_CURRENT_SOURCE_DIR}/PC/python_ver_rc.h
  ${CMAKE_CURRENT_SOURCE_DIR}/PC/python_nt.rc
)

set(python_frozenmodules
  Python/frozen_modules/importlib._bootstrap.h
  Python/frozen_modules/importlib._bootstrap_external.h
  Python/frozen_modules/zipimport.h
  Python/frozen_modules/builtins.h
  Python/frozen_modules/abc.h
  Python/frozen_modules/codecs.h
  Python/frozen_modules/io.h
  Python/frozen_modules/_collections_abc.h
  Python/frozen_modules/_sitebuiltins.h
  Python/frozen_modules/genericpath.h
  Python/frozen_modules/ntpath.h
  Python/frozen_modules/posixpath.h
  Python/frozen_modules/os.h
  Python/frozen_modules/site.h
  Python/frozen_modules/stat.h
  Python/frozen_modules/linecache.h
  Python/frozen_modules/importlib.util.h
  Python/frozen_modules/importlib.machinery.h
  Python/frozen_modules/runpy.h
  Python/frozen_modules/__hello__.h
  Python/frozen_modules/__phello__.h
  Python/frozen_modules/__phello__.ham.h
  Python/frozen_modules/__phello__.ham.eggs.h
  Python/frozen_modules/__phello__.spam.h
  Python/frozen_modules/frozen_only.h
  Python/frozen_modules/getpath.h
)

if(${ARCH} STREQUAL "x64")
  set(x64_sources
    Modules/_hacl/Hacl_Hash_Blake2b_Simd256.c
    Modules/_hacl/Hacl_Hash_Blake2s_Simd128.c
  )
endif()

add_library(python SHARED
  ${python_headers}
  Modules/_abc.c
  Modules/_bisectmodule.c
  Modules/blake2module.c
  Modules/_codecsmodule.c
  Modules/_collectionsmodule.c
  Modules/_csv.c
  Modules/_functoolsmodule.c
  Modules/_hacl/Hacl_Hash_MD5.c
  Modules/_hacl/Hacl_Hash_SHA1.c
  Modules/_hacl/Hacl_Hash_SHA2.c
  Modules/_hacl/Hacl_Hash_SHA3.c
  Modules/_hacl/Hacl_HMAC.c
  Modules/_hacl/Hacl_Streaming_HMAC.c
  Modules/_hacl/Lib_Memzero0.c
  Modules/_hacl/Hacl_Hash_Blake2b.c
  Modules/_hacl/Hacl_Hash_Blake2s.c
  ${x64_sources}
  Modules/_heapqmodule.c
  Modules/_json.c
  Modules/_localemodule.c
  Modules/_lsprof.c
  Modules/_pickle.c
  Modules/_randommodule.c
  Modules/_sre/sre.c
  Modules/_sre/sre.h
  Modules/_sre/sre_constants.h
  Modules/_sre/sre_lib.h
  Modules/_stat.c
  Modules/_struct.c
  Modules/_suggestions.c
  Modules/_weakref.c
  Modules/arraymodule.c
  Modules/atexitmodule.c
  Modules/binascii.c
  Modules/cmathmodule.c
  Modules/_datetimemodule.c
  Modules/errnomodule.c
  Modules/faulthandler.c
  Modules/gcmodule.c
  Modules/getbuildinfo.c
  Modules/getpath.c
  Modules/hmacmodule.c
  Modules/itertoolsmodule.c
  Modules/main.c
  Modules/mathintegermodule.c
  Modules/mathmodule.c
  Modules/md5module.c
  Modules/mmapmodule.c
  Modules/msvcrtmodule.c
  Modules/_opcode.c
  Modules/_operator.c
  Modules/posixmodule.c
  Modules/rotatingtree.c
  Modules/sha1module.c
  Modules/sha2module.c
  Modules/sha3module.c
  Modules/signalmodule.c
  Modules/_statisticsmodule.c
  Modules/symtablemodule.c
  Modules/_sysconfig.c
  Modules/_threadmodule.c
  Modules/_tracemalloc.c
  Modules/_typesmodule.c
  Modules/_typingmodule.c
  Modules/timemodule.c
  Modules/xxsubtype.c
  Modules/_interpretersmodule.c
  Modules/_interpchannelsmodule.c
  Modules/_interpqueuesmodule.c
  Modules/_io/fileio.c
  Modules/_io/bytesio.c
  Modules/_io/stringio.c
  Modules/_io/bufferedio.c
  Modules/_io/iobase.c
  Modules/_io/textio.c
  Modules/_io/winconsoleio.c
  Modules/_io/_iomodule.c
  Modules/cjkcodecs/_codecs_cn.c
  Modules/cjkcodecs/_codecs_hk.c
  Modules/cjkcodecs/_codecs_iso2022.c
  Modules/cjkcodecs/_codecs_jp.c
  Modules/cjkcodecs/_codecs_kr.c
  Modules/cjkcodecs/_codecs_tw.c
  Modules/cjkcodecs/multibytecodec.c
  Modules/_winapi.c
  Modules/winreg.c
  Objects/abstract.c
  Objects/boolobject.c
  Objects/bytearrayobject.c
  Objects/bytes_methods.c
  Objects/bytesobject.c
  Objects/call.c
  Objects/capsule.c
  Objects/cellobject.c
  Objects/classobject.c
  Objects/codeobject.c
  Objects/complexobject.c
  Objects/descrobject.c
  Objects/dictobject.c
  Objects/enumobject.c
  Objects/exceptions.c
  Objects/fileobject.c
  Objects/floatobject.c
  Objects/frameobject.c
  Objects/funcobject.c
  Objects/genericaliasobject.c
  Objects/genobject.c
  Objects/interpolationobject.c
  Objects/iterobject.c
  Objects/listobject.c
  Objects/longobject.c
  Objects/memoryobject.c
  Objects/methodobject.c
  Objects/lazyimportobject.c
  Objects/moduleobject.c
  Objects/namespaceobject.c
  Objects/object.c
  Objects/obmalloc.c
  Objects/odictobject.c
  Objects/picklebufobject.c
  Objects/rangeobject.c
  Objects/sentinelobject.c
  Objects/setobject.c
  Objects/sliceobject.c
  Objects/structseq.c
  Objects/templateobject.c
  Objects/tupleobject.c
  Objects/typeobject.c
  Objects/typevarobject.c
  Objects/unicode_format.c
  Objects/unicodectype.c
  Objects/unicode_formatter.c
  Objects/unicode_writer.c
  Objects/unicodeobject.c
  Objects/unionobject.c
  Objects/weakrefobject.c
  Parser/myreadline.c
  Parser/lexer/state.c
  Parser/lexer/lexer.c
  Parser/lexer/layout.c
  Parser/lexer/number.c
  Parser/lexer/string.c
  Parser/tokenizer/source.c
  Parser/tokenizer/decoder.c
  Parser/tokenizer/api.c
  Parser/tokenizer/reader.c
  Parser/tokenizer/helpers.c
  Parser/token.c
  Parser/pegen.c
  Parser/pegen_errors.c
  Parser/action_helpers.c
  Parser/parser.c
  Parser/parser_invalid.c
  Parser/string_parser.c
  Parser/peg_api.c
  PC/invalid_parameter_handler.c
  PC/config.c
  PC/dl_nt.c
  Python/pyhash.c
  Python/_contextvars.c
  Python/_strptime.c
  Python/_warnings.c
  Python/asdl.c
  Python/assemble.c
  Python/ast.c
  Python/ast_preprocess.c
  Python/ast_unparse.c
  Python/bltinmodule.c
  Python/bootstrap_hash.c
  Python/brc.c
  Python/ceval.c
  Python/codecs.c
  Python/codegen.c
  Python/compile.c
  Python/context.c
  Python/critical_section.c
  Python/crossinterp.c
  Python/dynamic_annotations.c
  Python/dynload_win.c
  Python/errors.c
  Python/fileutils.c
  Python/flowgraph.c
  Python/frame.c
  Python/frozen.c
  Python/future.c
  Python/gc.c
  Python/gc_free_threading.c
  Python/gc_gil.c
  Python/getargs.c
  Python/getcompiler.c
  Python/getcopyright.c
  Python/getopt.c
  Python/getplatform.c
  Python/getversion.c
  Python/ceval_gil.c
  Python/hamt.c
  Python/hashtable.c
  Python/import.c
  Python/importdl.c
  Python/index_pool.c
  Python/initconfig.c
  Python/interpconfig.c
  Python/intrinsics.c
  Python/instruction_sequence.c
  Python/instrumentation.c
  Python/jit.c
  Python/jit_publish.c
  Python/legacy_tracing.c
  Python/lock.c
  Python/marshal.c
  Python/modsupport.c
  Python/mysnprintf.c
  Python/mystrtoul.c
  Python/object_stack.c
  Python/optimizer.c
  Python/optimizer_analysis.c
  Python/optimizer_symbols.c
  Python/parking_lot.c
  Python/pathconfig.c
  Python/perf_trampoline.c
  Python/perf_jit_trampoline.c
  Python/preconfig.c
  Python/pyarena.c
  Python/pyctype.c
  Python/pyfpe.c
  Python/pylifecycle.c
  Python/pymath.c
  Python/pytime.c
  Python/pystate.c
  Python/pystats.c
  Python/pystrcmp.c
  Python/pystrhex.c
  Python/pystrtod.c
  Python/remote_debugging.c
  Python/qsbr.c
  Python/dtoa.c
  Python/Python-ast.c
  Python/Python-tokenize.c
  Python/pythonrun.c
  Python/specialize.c
  Python/suggestions.c
  Python/slots.c
  Python/slots_generated.c
  Python/structmember.c
  Python/symtable.c
  Python/sysmodule.c
  Python/thread.c
  Python/traceback.c
  Python/tracemalloc.c
  Python/typecache.c
  Python/uniqueid.c
  Modules/zlibmodule.c
  ${python_frozenmodules}
  ${python_rc}
)

target_compile_definitions(python PRIVATE
  _USRDLL
  Py_BUILD_CORE
  Py_BUILD_CORE_BUILTIN
  Py_ENABLE_SHARED
  _Py_HAVE_ZLIB
  USE_ZLIB_CRC32
  MS_DLL_ID="${MS_DLL_ID}"
  FIELD3=${FIELD3}
  ORIGINAL_FILENAME="python${PROJECT_VERSION_MAJOR}${PROJECT_VERSION_MINOR}.dll"
  "PY3_DLLNAME=L\"python3\""
  VPATH="${CMAKE_CURRENT_SOURCE_DIR}"
  PREFIX=NULL
  EXEC_PREFIX=NULL
  PLATLIBDIR="DLLs"
  VERSION="${MS_DLL_ID}"
  _WIN32_WINNT=0x0A00
  WINVER=0x0A00
  NTDDI_VERSION=0x0A000007
  $<$<CONFIG:Debug>:DEBUG>
  $<$<CONFIG:RelWithDebInfo>:NDEBUG>
)

if(${ARCH} STREQUAL "x64")
  target_compile_definitions(python PRIVATE
    _Py_HACL_CAN_COMPILE_VEC128
    _Py_HACL_CAN_COMPILE_VEC256
    HACL_CAN_COMPILE_VEC128
    HACL_CAN_COMPILE_VEC256
  )
endif()

target_include_directories(python PRIVATE
  Include
  Include/cpython
  Include/internal
  Include/internal/mimalloc
  Modules/_hacl
  Modules/_hacl/include
  PC/
  ${CMAKE_CURRENT_SOURCE_DIR}/
)

target_compile_options(python PRIVATE
  /ZW
  /MP
  /sdl-
)

set(PY_SHARED_LIB_NAME ${PROJECT_NAME}${PROJECT_VERSION_MAJOR}${PROJECT_VERSION_MINOR})
set_target_properties(python PROPERTIES
  OUTPUT_NAME ${PY_SHARED_LIB_NAME}
  COMPILE_PDB_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}
  COMPILE_PDB_NAME ${PY_SHARED_LIB_NAME}
)

target_link_libraries(python
  PRIVATE
    debug vccorlibd.lib
    optimized vccorlib.lib
    debug msvcrtd.lib
    optimized msvcrt.lib
    ZLIB::ZLIBSTATIC
    ws2_32.lib
    version.lib
    Advapi32.lib
    Kernel32.lib
    Pathcch.lib
    Bcrypt.lib
)

target_link_options(python PRIVATE
  /NODEFAULTLIB:vccorlibd
  /NODEFAULTLIB:msvcrtd
  /NODEFAULTLIB:vccorlib
  /NODEFAULTLIB:msvcrt
  /INCREMENTAL:NO
  /MANIFEST:NO # manifest included from python_nt.rc
  /debug:full
)

add_dependencies(gen.frozen script.find_python)

add_library(python3dll SHARED
  PC/python3dll.c
  ${python_rc}
)

target_compile_definitions(python3dll PRIVATE
  _USRDLL
  Py_BUILD_CORE
  Py_BUILD_CORE_BUILTIN
  Py_ENABLE_SHARED
  _Py_HAVE_ZLIB
  MS_DLL_ID="${MS_DLL_ID}"
  FIELD3=${FIELD3}
  ORIGINAL_FILENAME="python3.dll"
  "PY3_DLLNAME=L\"python3\""
  "PYTHON_DLL_NAME=\"python${PROJECT_VERSION_MAJOR}${PROJECT_VERSION_MINOR}\""
  _WIN32_WINNT=0x0A00
  WINVER=0x0A00
  NTDDI_VERSION=0x0A000007
  $<$<CONFIG:Debug>:DEBUG>
  $<$<CONFIG:RelWithDebInfo>:NDEBUG>
)

target_include_directories(python3dll PRIVATE
    Include/
    Include/internal
    PC/
    INTERFACE
    $<INSTALL_INTERFACE:Include>
)

set(LIB_NAME ${PROJECT_NAME}${PROJECT_VERSION_MAJOR})
set_target_properties(python3dll PROPERTIES
  OUTPUT_NAME ${LIB_NAME}
  COMPILE_PDB_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}
  COMPILE_PDB_NAME ${LIB_NAME}
)

target_link_libraries(python3dll
  PRIVATE
    debug vccorlibd.lib
    optimized vccorlib.lib
    debug msvcrtd.lib
    optimized msvcrt.lib
    ZLIB::ZLIBSTATIC
    python
    ws2_32.lib
    version.lib
    Advapi32.lib
    Kernel32.lib
    Pathcch.lib
    Bcrypt.lib
    WindowsApp.lib
)

target_link_options(python3dll PRIVATE
  /NODEFAULTLIB:vccorlibd
  /NODEFAULTLIB:msvcrtd
  /NODEFAULTLIB:vccorlib
  /NODEFAULTLIB:msvcrt
  /INCREMENTAL:NO
  /MANIFEST:NO # manifest included from python_nt.rc
  /debug:full
)


########################################################################
## Modules
########################################################################
set(PYTHON_MODULES)

macro(add_py_module)
  set(options)
  set(oneValueArgs NAME )
  set(multiValueArgs SOURCES DEFINITIONS INCLUDES LIBRARIES)
  cmake_parse_arguments(PY_MODULE "${options}" "${oneValueArgs}"
                        "${multiValueArgs}" ${ARGN}
  )

  list(APPEND PYTHON_MODULES ${PY_MODULE_NAME})

  add_library(${PY_MODULE_NAME} SHARED
    ${PY_MODULE_SOURCES}
  )

  target_compile_definitions(${PY_MODULE_NAME} PRIVATE
      Py_BUILD_CORE_MODULE
      Py_ENABLE_SHARED
      MS_DLL_ID="${MS_DLL_ID}"
      PYTHON_DLL_NAME="python${PROJECT_VERSION_MAJOR}${PROJECT_VERSION_MINOR}"
      "PY3_DLLNAME=L\"python3\""
      _WIN32_WINNT=0x0A00
      WINVER=0x0A00
      NTDDI_VERSION=0x0A000007
      $<$<CONFIG:Debug>:DEBUG>
      $<$<CONFIG:RelWithDebInfo>:NDEBUG>
      ${PY_MODULE_DEFINITIONS}
  )

  target_compile_options(${PY_MODULE_NAME} PRIVATE
    /ZW
    /MP
    /sdl-
  )

  target_include_directories(${PY_MODULE_NAME} PRIVATE
      Include/
      Include/internal
      PC/
      ${PY_MODULE_INCLUDES}
  )

  set_target_properties(${PY_MODULE_NAME} PROPERTIES
    SUFFIX ".pyd"
    COMPILE_PDB_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}
    COMPILE_PDB_NAME ${PY_MODULE_NAME}
  )

  target_link_libraries(${PY_MODULE_NAME}
    PRIVATE
      debug vccorlibd.lib
      optimized vccorlib.lib
      debug msvcrtd.lib
      optimized msvcrt.lib
      ${PY_MODULE_LIBRARIES}
      python
      ws2_32.lib
      version.lib
      Advapi32.lib
      Kernel32.lib
      Pathcch.lib
      Bcrypt.lib
      WindowsApp.lib
  )

 target_link_options(${PY_MODULE_NAME} PRIVATE
  /NODEFAULTLIB:vccorlibd
  /NODEFAULTLIB:msvcrtd
  /NODEFAULTLIB:vccorlib
  /NODEFAULTLIB:msvcrt
  /INCREMENTAL:NO
  /debug:full
  /SAFESEH:NO
  )
endmacro()

add_py_module(NAME _asyncio
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_asynciomodule.c
)


## _bz2
add_py_module(NAME _bz2
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_bz2module.c
  LIBRARIES
    bzip2::bzip2
)

## _ctypes
add_py_module(NAME _ctypes
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_ctypes/ctypes.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_ctypes/_ctypes.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_ctypes/callbacks.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_ctypes/callproc.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_ctypes/cfield.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_ctypes/malloc_closure.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_ctypes/stgdict.c
  DEFINITIONS
    FFI_BUILDING #USING_MALLOC_CLOSURE_DOT_C=1
  LIBRARIES
    libffi::libffi
    OleAut32.lib
    Ole32.lib
)

## _decimal
if(${ARCH} STREQUAL "x64" OR ${ARCH} STREQUAL "arm64")
  set(_decimal_arch_headers ${mpdecimal_SOURCE_DIR}/libmpdec/mpdecimal64vc.h)
else()
  set(_decimal_arch_headers ${mpdecimal_SOURCE_DIR}/libmpdec/mpdecimal32vc.h)
endif()

if(${ARCH} STREQUAL "x64")
  set(_decimal_arch_sources ${mpdecimal_SOURCE_DIR}/libmpdec/vcdiv64.asm)
endif()

add_py_module(NAME _decimal
  SOURCES
    ${mpdecimal_SOURCE_DIR}/libmpdec/basearith.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/bits.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/constants.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/convolute.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/crt.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/difradix2.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/fnt.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/fourstep.h
    Modules/_decimal/windows/mpdecimal.h
    ${_decimal_arch_headers}
    ${mpdecimal_SOURCE_DIR}/libmpdec/numbertheory.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/sixstep.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/transpose.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/typearith.h
    ${mpdecimal_SOURCE_DIR}/libmpdec/umodarith.h
    Modules/_decimal/_decimal.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/basearith.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/constants.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/context.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/convolute.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/crt.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/difradix2.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/fnt.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/fourstep.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/io.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/mpalloc.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/mpdecimal.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/numbertheory.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/sixstep.c
    ${mpdecimal_SOURCE_DIR}/libmpdec/transpose.c
    ${_decimal_arch_sources}
  DEFINITIONS
    BUILD_LIBMPDEC
    _CRT_SECURE_NO_WARNINGS
    ANSI
  INCLUDES
    Modules/_decimal/libmpdec
    Modules/_decimal/windows
    ${mpdecimal_SOURCE_DIR}/libmpdec
)

if(${ARCH} STREQUAL "win32")
  target_compile_definitions(_decimal PRIVATE
    CONFIG_32
    PPRO
    MASM
  )
elseif(${ARCH} STREQUAL "x64")
  target_compile_definitions(_decimal PRIVATE
    CONFIG_64
    MASM
  )
elseif(${ARCH} STREQUAL "arm")
  target_compile_definitions(_decimal PRIVATE
    CONFIG_32
    ANSI
  )
elseif(${ARCH} STREQUAL "arm64")
  target_compile_definitions(_decimal PRIVATE
    CONFIG_64
    ANSI
  )
endif()

## _elementtree
add_py_module(NAME _elementtree
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_elementtree.c
  DEFINITIONS
    _CRT_SECURE_NO_WARNINGS
    XML_STATIC
  LIBRARIES
    expat::expat
)

## _hashlib
add_py_module(NAME _hashlib
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_hashopenssl.c
  LIBRARIES
    openssl::crypto
)

## _lzma
add_py_module(NAME _lzma
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_lzmamodule.c
  LIBRARIES
    liblzma::liblzma
)

## _multiprocessing
add_py_module(NAME _multiprocessing
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_multiprocessing/multiprocessing.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_multiprocessing/multiprocessing.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_multiprocessing/semaphore.c
)

## _overlapped
add_py_module(NAME _overlapped
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/overlapped.c
  LIBRARIES
    Mswsock.lib
)

## _queue
add_py_module(NAME _queue
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_queuemodule.c
)

## _socket
add_py_module(NAME _socket
 SOURCES
   ${CMAKE_CURRENT_SOURCE_DIR}/Modules/socketmodule.h
   ${CMAKE_CURRENT_SOURCE_DIR}/Modules/socketmodule.c
 LIBRARIES
   iphlpapi.lib
)

## _sqlite3
add_py_module(NAME _sqlite3
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/connection.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/cursor.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/microprotocols.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/module.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/prepare_protocol.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/row.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/statement.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/util.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/blob.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/connection.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/cursor.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/microprotocols.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/module.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/prepare_protocol.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/row.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/statement.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/util.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_sqlite/blob.c
  DEFINITIONS
    # PY_SQLITE_HAVE_SERIALIZE # cpython 3.11.6 enables this. Causes link failure with our current sqlite lib
    PY_SQLITE_ENABLE_LOAD_EXTENSION
  LIBRARIES
    sqlite3::sqlite3
)

## _ssl
add_py_module(NAME _ssl
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_ssl.c
  DEFINITIONS
    _CRT_SECURE_NO_WARNINGS
  LIBRARIES
    openssl::ssl
    openssl::crypto
    crypt32.lib
)

## pyexpat
add_py_module(NAME pyexpat
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/pyexpat.c
  DEFINITIONS
    _CRT_SECURE_NO_WARNINGS
    PYEXPAT_EXPORTS
    XML_STATIC
  LIBRARIES
    expat::expat
)

## select
add_py_module(NAME select
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/selectmodule.c
)

## unicodedata
add_py_module(NAME unicodedata
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/unicodedata_db.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/unicodename_db.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/unicodedata.c
)

## _uuid
add_py_module(NAME _uuid
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_uuidmodule.c
  LIBRARIES
    rpcrt4.lib
)

## _zstd
add_py_module(NAME _zstd
  SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_zstd/_zstdmodule.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_zstd/buffer.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_zstd/zstddict.h
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_zstd/_zstdmodule.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_zstd/compressor.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_zstd/decompressor.c
    ${CMAKE_CURRENT_SOURCE_DIR}/Modules/_zstd/zstddict.c
  LIBRARIES
    zstd::libzstd_static
)

include(CMakePackageConfigHelpers)
write_basic_package_version_file(
  ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}-config-version.cmake
  VERSION ${PROJECT_VERSION}
  COMPATIBILITY AnyNewerVersion
)

install(TARGETS python3dll python EXPORT python
  RUNTIME DESTINATION bin
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  INCLUDES DESTINATION include/${PROJECT_NAME}${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}
)

install(DIRECTORY
  ${CMAKE_CURRENT_SOURCE_DIR}/Include/
  DESTINATION include/${PROJECT_NAME}${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}
)

install(FILES
  ${CMAKE_CURRENT_SOURCE_DIR}/PC/pyconfig.h
  DESTINATION include/${PROJECT_NAME}${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}
)


foreach(PYTHON_MODULE IN LISTS PYTHON_MODULES)
  install(TARGETS ${PYTHON_MODULE}
    RUNTIME DESTINATION bin/python/DLLs
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
  )

  install(FILES
    ${PROJECT_BINARY_DIR}/RelWithDebInfo/${PYTHON_MODULE}.pdb
    DESTINATION lib
    CONFIGURATIONS RelWithDebInfo
  )

  install(FILES
    ${PROJECT_BINARY_DIR}/Debug/${PYTHON_MODULE}.pdb
    DESTINATION lib
    CONFIGURATIONS Debug
  )
endforeach(PYTHON_MODULE IN LISTS PYTHON_MODULES)

install(DIRECTORY
    ${CMAKE_CURRENT_SOURCE_DIR}/Lib
    DESTINATION bin/python
    PATTERN plat-* EXCLUDE
    PATTERN msilib EXCLUDE
    PATTERN lib-tk EXCLUDE
    PATTERN curses EXCLUDE
    PATTERN bsddb EXCLUDE
    PATTERN *test EXCLUDE
    PATTERN idlelib EXCLUDE
    PATTERN __pycache__ EXCLUDE
)

install(FILES
  ${PROJECT_BINARY_DIR}/RelWithDebInfo/${LIB_NAME}.pdb
  ${PROJECT_BINARY_DIR}/RelWithDebInfo/${PY_SHARED_LIB_NAME}.pdb
  DESTINATION lib
  CONFIGURATIONS RelWithDebInfo
)
install(FILES
  ${PROJECT_BINARY_DIR}/Debug/${LIB_NAME}.pdb
  ${PROJECT_BINARY_DIR}/Debug/${PY_SHARED_LIB_NAME}.pdb
  DESTINATION lib
  CONFIGURATIONS Debug
)

install(EXPORT ${PROJECT_NAME}
  FILE
  ${PROJECT_NAME}.cmake
  NAMESPACE
    ${PROJECT_NAME}::
  DESTINATION
    lib/cmake/${PROJECT_NAME}
)

install(FILES
  ${CMAKE_CURRENT_SOURCE_DIR}/cmake/${PROJECT_NAME}-config.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}-config-version.cmake
  DESTINATION
    lib/cmake/${PROJECT_NAME}
)

export(TARGETS ${PROJECT_NAME} python3dll
  FILE
  ${CMAKE_CURRENT_BINARY_DIR}/${PROJECT_NAME}-config.cmake
  NAMESPACE ${PROJECT_NAME}::
)
