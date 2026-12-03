TARGET ?= $(notdir $(shell pwd))
FILES = \
	Makefile \
	driver/Makefile \
	driver/scull.c \
	driver/scull.h \
	src/Makefile \
	src/producer.c \
	src/consumer.c

.PHONY: zip
zip: $(TARGET).zip

$(TARGET).zip: $(FILES)
	zip -r $@ $^
