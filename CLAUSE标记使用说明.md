clause子句，是指sql的片段或一块内容

clause有几个常用的属性：

1.  **prepend 前缀 输出在子句前，常用 and 分号之类** 
2.  **assert 断言 子句输出的条件表达式，目前只支持固定和自定义函数，后面版本将支持表达式** 

常用的内置断言
isNull,isNotEmpty,isAllNotEmpty,isNullOrEmpty,isEqual,isGreater,isLess,isGreaterOrEqual,isLessOrEqual,hasTime,hasValue,isDbType
可以通过spring配置追加自定义断言
    
3.  **nvl 空替代 当子句的内容输出为空时，用nvl里的值进行替代，一般用作insert语句，插入默认值** 
    空字符中 nvl="''" 数字0 nvl="''" 空 nvl="NULL"

4.  **parent 子句继承或子句宏 子句和sql一样，可以单独定义，需指定id。继承传入参数名，会按顺序替换子句里的占位符** 


下面的列子 BIRTHDAY,birthday,birthdayEnd 替换掉 {0} {1} {2} 其中{3}没有传入，会被替换成空
```
<clause parent="DateSpan" params="BIRTHDAY,birthday,birthdayEnd" ></clause>

<clause id="DateSpan" >
    <clause prepend="and" assert="isNotEmpty([{1}])" >
      <clause assert="isNotEmpty({3})">{3}.</clause><![CDATA[{0} >= ]]><method name="beginDate">[{1}]</method>
    </clause>
    <clause prepend="and" assert="isNotEmpty([{2}])" >
      <clause assert="!isNullOrEmpty({3})">{3}.</clause><![CDATA[{0} < ]]><method name="endDate">[{2}]</method>
    </clause>
</clause>
```