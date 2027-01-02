# Makefile for NoMount

ifeq ($(filter /%,$(src)),)
NM_REAL_PATH := $(realpath $(srctree)/$(src))
else
NM_REAL_PATH := $(realpath $(src))
endif

NOMOUNT_COMMITS := $(shell \
    d='$(NM_REAL_PATH)'; \
    while [ -n "$$d" ] && [ "$$d" != "/" ] && [ ! -d "$$d/.git" ]; do d=$$(dirname "$$d"); done; \
    if [ -d "$$d/.git" ] && git -C "$$d" remote get-url origin 2>/dev/null | grep -q 'nomount'; then \
        git -C "$$d" rev-list --count HEAD 2>/dev/null; \
    fi)

ifneq ($(NOMOUNT_COMMITS),)
ccflags-y += -DNOMOUNT_COMMIT_COUNT=\"$(NOMOUNT_COMMITS)\"
endif

obj-$(CONFIG_NOMOUNT) += nomount.o
ccflags-y += -std=gnu11 -Wno-declaration-after-statement -O3 -fno-stack-protector

ifeq ($(shell grep -qE '\(\*[[:space:]]*__get\)' $(srctree)/include/linux/xattr.h 2>/dev/null && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS_XATTR__GET
endif

# Older kernels may backport the four-argument statx/getattr API.
ifeq ($(shell grep -qE 'vfs_getattr_nosec([^;]*,){3}' $(srctree)/include/linux/fs.h 2>/dev/null && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS_GETATTR_REQUEST_MASK
endif

# Some downstream kernels remove ->iterate from file_operations while
# keeping an older LINUX_VERSION_CODE. Detect the field signature directly.
ifeq ($(shell grep -w iterate $(srctree)/include/linux/fs.h 2>/dev/null | grep -q dir_context && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS_ITERATE
endif

# Legacy (e.g. 4.4) VFS API detection. Each feature is probed in the
# headers actually being built against, so backported trees keep using
# the modern path whenever the modern API is present.
ifeq ($(shell grep -qw iterate_shared $(srctree)/include/linux/fs.h 2>/dev/null && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS_ITERATE_SHARED
endif

ifeq ($(shell grep -qE '\(\*get_link\)' $(srctree)/include/linux/fs.h 2>/dev/null && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS_GET_LINK
endif

ifeq ($(shell grep -qw lookup_one_len_unlocked $(srctree)/include/linux/namei.h 2>/dev/null && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS_LOOKUP_ONE_LEN_UNLOCKED
endif

# Split ->rename (4 args) / ->rename2 (5 args, flags) inode operations.
ifeq ($(shell grep -qE '\(\*rename2\)' $(srctree)/include/linux/fs.h 2>/dev/null && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS_RENAME2
endif

# xattr_handler ->get/->set taking an explicit inode argument.
ifeq ($(shell grep -A2 -E '\(\*get\)' $(srctree)/include/linux/xattr.h 2>/dev/null | grep -q 'struct inode' && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS_XATTR_INODE
endif

ifeq ($(shell grep -qw __vfs_getxattr $(srctree)/include/linux/xattr.h 2>/dev/null && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS___VFS_GETXATTR
endif

# Salted full_name_hash(salt, name, len) vs legacy full_name_hash(name, len).
ifeq ($(shell grep -qE 'full_name_hash.*const void' $(srctree)/include/linux/dcache.h 2>/dev/null && echo 1 || echo 0),1)
ccflags-y += -DNM_HAS_FULL_NAME_HASH_SALT
endif
