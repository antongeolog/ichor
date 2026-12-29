HFILES = color.h config.h drawing.h Explosion.h FluidGrid.h GameMode.h \
         HighScoreSheet.h Input.h Menu.h Particle.h Player.h Texture.h \
         Timer.h tweak.h util.h vec.h

CXXFILES = drawing.cc DuelMode.cc GalagaMode.cc HighScoreMode.cc main.cc \
		   Menu.cc Texture.cc util.cc

CXXFLAGS = -O2 `sdl-config --cflags` -DNDEBUG
LDLIBS = `sdl-config --libs` -lSDL_ttf -lSDL_image -lopengl32 -lglu32 -lfreeglut

ichor: $(HFILES) $(CXXFILES)
	g++ -o ichor -O2 -DNDEBUG `sdl-config --cflags` drawing.cc DuelMode.cc GalagaMode.cc HighScoreMode.cc main.cc Menu.cc Texture.cc util.cc `sdl-config --libs` -lSDL_ttf -lSDL_image -lopengl32 -lglu32 -lfreeglut

	
