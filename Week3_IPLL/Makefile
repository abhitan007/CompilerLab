# Makefile for nanoC lexer

LEX = flex
CC = gcc
CFLAGS = -lfl

TARGET = lexer

all: $(TARGET)

$(TARGET): lex.yy.c
	$(CC) lex.yy.c -o $(TARGET) $(CFLAGS)

lex.yy.c: a3_230101003.l
	$(LEX) a3_230101003.l

run: $(TARGET)
	./$(TARGET) < a3_230101003_test.nc

clean:
	rm -f lex.yy.c $(TARGET) a3_230101003_token.txt a3_230101003_st.txt