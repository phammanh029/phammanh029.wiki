Welcome to the phammanh029 wiki!
How to display gtest on visual studio.
1. install gtest adapter
2. implement gtest unit test  as executable project
3. if gtest unit test project has dll dependencies, you must be copy it to project directory, so gtest adapter can discover test.
4. To run test, you must be copy dll dependents to binary directory of gtest unit test project.