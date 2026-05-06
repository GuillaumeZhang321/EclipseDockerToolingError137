CXXFLAGS =	-O2 -g -Wall -fmessage-length=0

OBJS =		A.o B.o

LIBS =

TARGET =	A.exe B.exe


all: delay $(TARGET)

delay:	
	@sleep 29.8


%.exe : %.o
	$(CXX) -o $@ $< $(LIBS)
	
%.o : %.c
	$(CXX) -c $@ $< $(LIBS)


clean:
	rm -f $(OBJS) $(TARGET)
