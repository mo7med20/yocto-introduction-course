CROSS_COMPILE ?= aarch64-linux-

CC = $(CROSS_COMPILE)gcc

CFLAGS = -Wall -Wextra -O2
PICFLAGS = -fPIC

TARGET = hello
LIBRARY = libmessage.so

all: $(TARGET) $(LIBRARY)

# Compile the shared-library source
message.o: message.c message.h
	$(CC) $(CFLAGS) $(PICFLAGS) -c message.c -o message.o

# Build the shared library
$(LIBRARY): message.o
	$(CC) -shared -o $(LIBRARY) message.o

# Compile the application source
main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

# Link the application against the shared library
$(TARGET): main.o $(LIBRARY)
	$(CC) -o $(TARGET) main.o -L. -lmessage \
		-Wl,-rpath,'$$ORIGIN'

# Remove generated files
clean:
	rm -f $(TARGET) $(LIBRARY) *.o

.PHONY: all clean
