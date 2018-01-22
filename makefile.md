#<center>makefile</center>

[TOC]

##一、makefile 调试手段

### 1、`info` 打印

```shell
$(info, "here add the debug info")
```

###2、`warning`打印

```shell
$(warning, "here add the debug info")
```

### 3、`error`打印

```shell
$(error "error: this will stop the compile") ##可以停止当前 Makefile 的编译
```

### 4、`info`打印变量

```shell
$(info, $(TargetDevice))
```

### 5、`echo`增加调试信息

```shell
test : $(files) shared libdll
	@echo "start the compile of xxxxxx"
	@echo $(files)
	gcc -L/home/test_code -g -o0 -o test $(files) -lstdc++ -DMACRO=macroName -lshared
```



## 二、支持多种语言的 Makefile 通用模板，更简洁

```shell 
export MAKE := make
export AS   := ${CROSS_TOOL}as
export LD   := ${CROOS_TOOL}ld
export CC   := ${CROOS_TOOL}gcc
export AR   := ${CROOS_TOOL}ar
export NM   := ${CROOS_TOOL}nm
export STRIP:= ${CROOS_TOOL}strip
export LD   := ${CROOS_TOOL}ld
export OBJCOPY := ${CROSS_TOOL}objcopy
export OBJDUMP := ${CROSS_TOOL}objdump

ifeq ($(system), linux)
	RM = rm -rf
else
	RM = del /a/f/s/q
fi

dest := prj_name
out  := debug
LIB  := ${out}/mylib.a

PWD= $(shell pwd)

SRC    = $(shell find $(PWD) -name '*.[c|s|S]')
_OBJ   = $(patsubst %.c,%.o, $(patsubst %.S,o, $(patsubst %.s,%.o,$SRC)))
__OBJ  = $(foreach obj, $(__OBJ), $(addprefix ${out}/,,${obj}))
INCLUDE= $(foreach inc, $(dir $(shell find ${PWD} -name '*.h')), -l${inc})

export CFLAGS := ${INCLUDE}
export LDFLAGS:= -static --enable-stdcall-fixup -lwsock32
export ARFLAGS:= -rcsu

all:${LIB}
	$(CC) ${CFLAGS} -c -o ${out}/${dest} ${LIB} ${LDFLAGS}
	
${LIB} : ${out}
	${AR} ${ARFLAGS} $@ $&

${OUT}/%.o : %.c
	${CC} ${CFLAGS} ${INC} $^ -c -o $@

${OUT}/%.o : %s
	${CC} ${CFLAGS} ${INC} $^ -c -o $@
	
${OUT}/%.o : %.S
	${CC} ${CFLAGS} ${INC} $^ -c -o $@
clean:
	@-${RM} ${out} ${dest} ${LIB}
```

## 三、Makefile 判断平台

## 四、gtest Makefile 研究

## 五、另一种风格的通用 Makefile

## 六、一条语句编译项目

```shell
d:\prj> gcc -g -I../serial/include -I../../comm/include test_serial.c -o test_serial serial.a comm.a
```



## 七、`vpath`注意事项

```shell
# makefile 中
vpath %.c  ../module/source#尾部不能有任何东西，空格都不行
vpath %.c ../prj/source#尾部不能有任何东西，空格都不行
```













