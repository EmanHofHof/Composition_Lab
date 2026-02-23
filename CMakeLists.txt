cmake_minimum_required(VERSION 4.1)
project(Composition_Lab1)

set(CMAKE_CXX_STANDARD 20)

add_executable(Composition_Lab1 main.cpp
        BankAccount.cpp
        BankAccount.h
        CheckingAccount.cpp
        CheckingAccount.h
        SavingsAccount.cpp
        SavingsAccount.h
        Transaction.cpp
        Transaction.h)
