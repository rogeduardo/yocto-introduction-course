CROSS_COMPILE ?=
CC = $(CROSS_COMPILE)gcc

hello : libmessage.so main.c
	$(CC) main.c -o hello -L. -lmessage -Wl,-rpath,'$$ORIGIN'

libmessage.so: message.c
	$(CC) -fPIC -shared message.c -o libmessage.so

clean:
		rm -f hello libmessage.so