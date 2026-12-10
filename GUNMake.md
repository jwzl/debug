# 0. Makefile 有两种不同的语法区域
可以把 GNU Make 理解成一个**命令组织和调度工具**。它本身不负责执行 `echo`、`cp`、`cat` 等 Linux 命令，而是负责确定什么时候执行这些命令，并把命令交给 Shell。
## 第一种：Makefile 描述区域
例如：
```makefile
A = Hello
B := World

TARGET = output.bin
```
这些内容是 GNU Make 自己解析的，用于定义变量、规则和构建关系。
这里不会因为出现 `echo` 就自动执行 Shell 命令。

### 第二种：Recipe 命令执行区域
例如：
```makefile
all:
	echo Hello
	pwd
	ls
```
注意：`echo`、`pwd`、`ls` 前面必须是 TAB（制表符）。
这里的命令属于 Recipe。
GNU Make 处理到 Recipe 时，会将其中的命令交给 Shell 执行。
可以理解为：

```text
Makefile
   |
   v
GNU Make 解析
   |
   v
发现目标 all 需要执行
   |
   v
读取 all 对应的 Recipe
   |
   v
将 Recipe 中的命令交给 Shell
   |
   v
Shell 执行 echo、pwd、ls
```

## 2. 为什么 Recipe 中可以写 Make 函数？

例如：
```makefile
A = 1

all:
	$(if $(A),echo YES,echo NO)
```

这里发生了两件事。
**第一步：GNU Make 展开 Make 函数**

```makefile
$(if $(A),echo YES,echo NO)
```

因为 `A=1`，所以 GNU Make 得到：

```bash
echo YES
```

**第二步：交给 Shell 执行**
由于这段内容位于 Recipe 中，GNU Make 会把展开后的命令交给 Shell。
最终相当于执行：

```bash
/bin/sh -c 'echo YES'
```
所以输出：
```text
YES
```

# 1.  GNU Make 函数定义的 基础语法
GNU Make 中定义函数主要有两种方式：
1. 变量形式定义函数：通过 = 或 := 定义，配合 $(call ...) 调用。
2. define 指令定义多行函数：适合定义较复杂的函数

## 1.1 变量形式定义函数：
**函数名 = 函数内容**
**定义：**  my_func = echo $(1) $(2)
**调用：**  $(call my_func,Hello,World)
| 参数 | 含义 |
|---|---|
| `$(1)` | 第一个参数 |
| `$(2)` | 第二个参数 |
| `$(3)` | 第三个参数 |
| `$(0)` | 函数名称 |

## 1.2 使用 define 定义多行函数
当函数内容比较复杂时，可以使用 define 和 endef。

语法：
**define 函数名**
**函数内容**
**endef**

例如：
```makefile
定义：
define my_func
	echo "Parameter 1: $(1)"
	echo "Parameter 2: $(2)"
	echo "Parameter 3: $(3)"
endef

调用：
$(call my_func,Hello,World,Make)
```

# 2. GNU Make 内置函数 if 的用法
**$(if condition,then-part,else-part)**
- 如果 condition 非空，返回并展开 then-part。
- 如果 condition 为空，返回并展开 else-part。
- 如果没有提供 else-part，条件为空时返回空字符串
then-part 和 else-part 可以包含 Make 表达式、Shell 命令文本，甚至其他 Make 函数。最终如何执行，取决于它们被展开的位置。

# 3. GNU Make 内置函数 $(strip ...) 的用法
GNU Make 的 strip 函数用于删除字符串首尾空格，并将连续空格压缩成一个空格。
```makefile
A =    Hello      World
all:
	@echo '$(strip $(A))'
输出：Hello World
```

# 4. Makefile 中的if_changed 函数探究
```makefile
定义：
if_changed = $(if $(strip $(any-prereq) $(arg-check)),\
    @set -e; \
    $(cmd_$(1)); \
    printf '%s\n' 'cmd_$@ := $(make-cmd)' > $(dot-target).cmd)

# $(strip $(any-prereq) $(arg-check))
- any-prereq	依赖文件是否发生变化
- arg-check	本次构建命令是否与上次保存的命令不同

# $(cmd_$(1)) : $(call if_changed,cat) 时，就得找cmd_cat 变量
# cmd_$@: 如果编译fit-dtb.blob， 展开后cmd_fit-dtb.blob
# $(make-cmd) :表示本次实际使用的完整构建命令, 是 Kbuild 自己定义的变量.
最终变成： 'cmd_fit-dtb.blob := mkimage -f auto -A arm -T firmware ...'
# $(dot-target).cmd
dot-target 通常表示在当前目标文件名前面加一个 .，用于生成对应的隐藏 .cmd 文件名。
例如，当前 Make 目标是fit-dtb.blob, dot-target = .fit-dtb.blob, $(dot-target).cmd 就是.fit-dtb.blob.cmd
不过要注意：前面的 . 不是 GNU Make 自动添加的，而是 Kbuild 对 dot-target 变量进行的赋值。


 
cmd_cat = cat $(filter-out $(PHONY), $^) > $@
```

# 5. $(call if_changed,cat) 的探究
Makefile 中的 $(call if_changed,cat) = GNU Make 的 call 函数用于调用带参数的 Make 函数 => $(call 函数名,参数1,参数2,...)
=> if_changed(cat)
```makefile
cmd_cat = cat $(filter-out $(PHONY), $^) > $@
```
将当前目标的所有非伪目标依赖文件，按照依赖列表中的顺序依次拼接，最后写入目标文件。
