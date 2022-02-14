

Create the application that will analyze and show statistics of specified directory that will handle recursive directories. It should print number of files and total number of lines (might as well count non-empty and empty lines). Provide unit tests for solutions.

    Application should use multithreading (keep in mind system limitations, you might need to control number of concurrent calls, e.g., use thread pool).

    Use std::filesystem

    Use GTest for Unit Tests

    As a bonus, you could also count words and letters and provide performance benchmarks (e.g., measure the impact of using the different number of threads).

parameters:

-t x: set number of thread used, default is 1

-p x: set path  to directory on which will work: default is path from place in which program is started

-b:  benchmark its possible set path on which benchmark will run by add parameters -p but parameters -t will be ignored