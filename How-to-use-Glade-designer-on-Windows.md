Instructions: (according to the instructions on: https://www.gtk.org/docs/installations/windows/#using-gtk-from-msys2-packages) - really tested and it is a simplest way.

1. Install [MSYS2](https://www.msys2.org/).
2. Run MSYS2 and run command: **pacman -Syu**, after some time (takes a while) it will tell you to close it manually (kill process, exit without using exit command)
2. Run MSYS2 again and hit the same command again **pacman -Syu**, now it should finish properly.
3. Run command **pacman -S mingw-w64-x86_64-glade**
4.  Go to the installation location of MSYS2
5. Run the Glade.exe, usually C:\msys64\mingw64\bin\Glade.exe

Done.