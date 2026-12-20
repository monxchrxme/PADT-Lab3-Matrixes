# Создаем исполняемый файл для тестов. Сюда мы передаем наш файл с макросами TEST()
add_executable(run_tests
        test_complex.cpp
        test_matrix.cpp
        test_square_matrix.cpp
        test_vector.cpp
        test_sparse_matrix.cpp
        test_diagonal_matrix.cpp
        test_triangular_matrix.cpp
        test_system_of_equations.cpp
)

target_link_libraries(run_tests PRIVATE PADT::Matrices GTest::gtest_main)
gtest_discover_tests(run_tests)
