# =============================================================================
# Makefile — Chicken Invaders (Cross-Platform: macOS / Windows MinGW)
# =============================================================================
# Build:   make  (or mingw32-make on Windows)
# Run:     make run
# Clean:   make clean
# =============================================================================

TARGET   = ChickenGame
SRCS     = main.cpp Game.cpp

ifeq ($(OS),Windows_NT)
    # Windows (MinGW / Code::Blocks)
    CXX      = g++
    CXXFLAGS = -std=c++17 -O2 -Wall -I.
    LDFLAGS  = -lfreeglut -lglu32 -lopengl32
    EXE      = .exe
    RUN_CMD  = .\$(TARGET)$(EXE)
    CLEAN_CMD = if exist $(TARGET)$(EXE) del /q /f $(TARGET)$(EXE)
else
    # macOS (Apple Silicon ARM64)
    CXX      = clang++
    CXXFLAGS = -std=c++17 -O2 -Wall -I.
    LDFLAGS  = -framework OpenGL -framework GLUT -Wno-deprecated
    EXE      =
    RUN_CMD  = ./$(TARGET)
    CLEAN_CMD = rm -f $(TARGET)
endif

# Default target
all: $(TARGET)$(EXE)

$(TARGET)$(EXE): $(SRCS)
	$(CXX) $(CXXFLAGS) $(SRCS) -o $(TARGET)$(EXE) $(LDFLAGS)
	@echo ""
	@echo "✅ Build successful! Run with: $(RUN_CMD)"
	@echo ""

run: all
	$(RUN_CMD)

clean:
	$(CLEAN_CMD)

.PHONY: all run clean
