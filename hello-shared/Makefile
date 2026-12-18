# ARM64 cross-compilation toolchain prefix
# Override, for example: make CROSS_COMPILE=aarch64-linux-gnu-
CROSS_COMPILE ?= aarch64-linux-

CC := $(CROSS_COMPILE)gcc

CPPFLAGS := -I.
CFLAGS := -Wall -Wextra -O2 -fPIC
SHARED_LDFLAGS := -shared
APP_LDFLAGS := -L.
APP_LDLIBS := -lmessage

EXECUTABLE := hello
LIBRARY := libmessage.so
EXECUTABLE_OBJECT := main.o
LIBRARY_OBJECT := message.o

.DEFAULT_GOAL := all

.PHONY: all clean

all: $(EXECUTABLE) $(LIBRARY)

$(LIBRARY): $(LIBRARY_OBJECT)
	$(CC) $(SHARED_LDFLAGS) -o $@ $^

$(LIBRARY_OBJECT): message.c message.h
	$(CC) $(CPPFLAGS) $(CFLAGS) -c -o $@ message.c

$(EXECUTABLE): $(EXECUTABLE_OBJECT) $(LIBRARY)
	$(CC) -o $@ $(EXECUTABLE_OBJECT) $(APP_LDFLAGS) $(APP_LDLIBS) \
		-Wl,-rpath,'$$ORIGIN'

$(EXECUTABLE_OBJECT): main.c message.h
	$(CC) $(CPPFLAGS) $(CFLAGS) -c -o $@ main.c

clean:
	rm -f $(EXECUTABLE_OBJECT) $(LIBRARY_OBJECT) $(EXECUTABLE) $(LIBRARY)
