### 1.反引号的使用 
    #!/bin/bash
    #using the backtick character  会把反引号里面当作一条命令来执行
    testing=`date`
    echo "The date and time are:$testing"
### 2.bc（支持浮点运算）
    #!/bin/bash
    var1=100
    var2=45
    var3=`echo "scale=4; $var1 / $var2" | bc`
    echo The answer for this is $var3
### 3.显示系统变量和转义字符  
    #!/bin/bash
    #display user information from system
    echo "User info fro userId:$USER"
    echo UID:$UID
    echo HOME:$HOME
    #换行
    echo -e '\n'      
    echo 'The cost of the item is \$15'
### 4.通过反引号获得当前日期并生成唯一文件名
    #!/bin/bash
    #copy the /usr/bin directory listing to a log file

    today=`date +%y%m%d`
    ls /usr/bin -al > log.$today
### 5.使用内联重定向计算表达式
    #!/bin/bash

    var1=10.45
    var2=43.67
    var3=33.2
    var4=71

    var5=`bc <<EOF
    scale=4
    a1 = $var1 * $var2
    b1 = $var3 * $var4
    a1 + b1
    EOF
    `
    echo The final answer for this mess is $var5
### 6.使用expr进行数学运算
    #!/bin/bash
    #An example of using the expr command

    var1=10
    var2=20
    var3=`expr $var2 / $var1`
    echo "The result is $var3"