if(COMMAND add_clang_executable)
	set(LLVM_LINK_COMPONENTS support)

	add_clang_executable(micropy-convert
		micropyconvert.cpp
	)
	target_link_libraries(micropy-convert
		PRIVATE
		clangTooling
		clangBasic
		clangASTMatchers
	)
else()
	add_executable(micropy-convert
		micropyconvert.cpp
	)
	if(TARGET clang-cpp)
		target_link_libraries(micropy-convert PRIVATE clang-cpp LLVM)
	else()
		target_link_libraries(micropy-convert
			PRIVATE
			clangTooling
			clangBasic
			clangASTMatchers
			LLVMSupport
		)
	endif()
endif()
