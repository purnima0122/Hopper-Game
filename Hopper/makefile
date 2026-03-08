CC ?= gcc
CFLAGS ?= -O2 -Wall

# Configure these if SDL2 is not in your default compiler paths.
SDL2_CFLAGS ?=
SDL2_LIBS ?= -lmingw32 -lSDL2main -lSDL2

TARGET := test.exe
SRC := test.c

all: $(TARGET)

$(TARGET): $(SRC) constants.h
	$(CC) $(CFLAGS) $(SDL2_CFLAGS) -o $(TARGET) $(SRC) $(SDL2_LIBS)

run: $(TARGET)
	.\$(TARGET)

clean:
	del /Q $(TARGET) 2>nul || exit /b 0
