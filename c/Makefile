PROGS = bench_ins bench_rand_ins bench_query bench_rtree empirical_density

OBJDIR = obj
# We now pull rtree and roaring from deps, but keep your modified bitmap_graphics in src
OBJS = $(addprefix $(OBJDIR)/, geode.o geohash.o timer.o bitmap_graphics.o rtree.o roaring.o)

# Include paths for the submodules
INCLUDES = -I./deps/libcount/include -I./deps/rtree -I./deps/roaring

CFLAGS = -g -Wall -std=c11 -O3 -lm -lstdc++ $(INCLUDES)

# Library path for libcount submodule
LIBCOUNT_A = ./deps/libcount/libcount.a

all : $(LIBCOUNT_A) ${PROGS}

# Rule for your project source files
$(OBJDIR)/%.o : src/%.c
	@mkdir -p $(@D)
	gcc -c ${CFLAGS} -o $@ $<

# Specific rules for dependencies now located in deps/
$(OBJDIR)/rtree.o : deps/rtree/rtree.c
	@mkdir -p $(@D)
	gcc -c ${CFLAGS} -o $@ $<

$(OBJDIR)/roaring.o : deps/roaring/roaring.c
	@mkdir -p $(@D)
	gcc -c ${CFLAGS} -o $@ $<

# Build libcount inside its submodule directory
$(LIBCOUNT_A):
	cd ./deps/libcount && $(MAKE)

# Linking the programs
# Using $(LIBCOUNT_A) directly ensures the binaries depend on the actual lib file
bench_ins : src/bench_ins.c ${OBJS} $(LIBCOUNT_A)
	gcc ${CFLAGS} -o $@ $^

bench_rand_ins : src/bench_rand_ins.c ${OBJS} $(LIBCOUNT_A)
	gcc ${CFLAGS} -o $@ $^

bench_query : src/bench_query.c ${OBJS} $(LIBCOUNT_A)
	gcc ${CFLAGS} -o $@ $^

bench_rtree : src/bench_rtree.c ${OBJS} $(LIBCOUNT_A)
	gcc ${CFLAGS} -o $@ $^

empirical_density : src/empirical_density.c ${OBJS} $(LIBCOUNT_A)
	gcc ${CFLAGS} -o $@ $^

clean :
	rm -rf ${PROGS} ${OBJDIR}
	cd deps/libcount && $(MAKE) clean
