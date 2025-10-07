# Version minimale de CMake requise
cmake_minimum_required(VERSION 3.10)

# Nom du projet
project(ProjetCi)

# Définir la version du projet (facultatif)
set(PROJECT_VERSION_MAJOR 1)
set(PROJECT_VERSION_MINOR 0)

# Options du compilateur (si besoin)
set(CMAKE_CXX_STANDARD 11)  # Utilisation de C++11
set(CMAKE_CXX_STANDARD_REQUIRED True)

# Ajouter les fichiers source du projet
# Vous pouvez aussi ajouter des fichiers de header si vous en avez
set(SOURCES_HELLO hello.cpp hello.h)

# Compilation de la librairie hello.o (partagée entre les exécutables)
add_library(hello STATIC ${SOURCES_HELLO})

# Compilation des exécutables
add_executable(main main.cpp)
add_executable(test1 test1.cpp)
add_executable(test2 test2.cpp)

# Lier les exécutables à la bibliothèque hello
target_link_libraries(main hello)
target_link_libraries(test1 hello)
target_link_libraries(test2 hello)
