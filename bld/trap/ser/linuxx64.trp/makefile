#pmake: build trap remote os_linux cpu_x64 ser x86

tree_depth = 4

host_cpu = x64
host_os  = linux

target_cpu = x86

srv = ser
which = TRAP
remote_link = 1

extra_objs = serlnx.obj

sys_dll = 1

inc_dirs   = -I"$(trap_dir)/lcl/linux/h"

!include $(trap_dir)/master.mif
