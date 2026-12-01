# catch2
FetchContent_Declare(
    Catch2
    GIT_REPOSITORY https://github.com/catchorg/Catch2.git
    GIT_TAG        v3.7.1
)
FetchContent_MakeAvailable(Catch2)

set(TEST_TARGET test-payment-transaction)
add_executable(${TEST_TARGET}
    TestMain.cpp
    TestPaymentHandler.cpp
)
target_include_directories(${TEST_TARGET} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/../include)
target_link_libraries(${TEST_TARGET} PRIVATE
    payment-core
    Catch2::Catch2
)