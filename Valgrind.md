If an error occurs somewhere in your application, you typically use a
debugger that supports you in finding the bug. However, sometimes your application may shows a hard to reproduce behavior and the stacktraces obtained using [GDB](GDB) don't help. This often happens when your program crosses array boundaries, uses deleted pointers, etc. For these situations, valgrind [http://valgrind.org/] is the perfect tool.

Install valgrind (only available on Linux) and prepare your application as described [here](GDB). Please note that you must have a valid .conf file and can not use jshawn here (see [GDB](GDB) for how to convert a jshawn file to a conf file). Then run

	  valgrind --tool=memcheck --leak-check=full NAME-OF-YOUR-SHAWN-EXECUTABLE -f file.conf

to start valgrind (replace NAME-OF-YOUR-SHAWN-EXECUTABLE with the name of your executable file). See the valgrind manual for how to interpret the output.
