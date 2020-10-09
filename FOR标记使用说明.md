 **循环标记，用于SQLMAP循环操作** 
```
<for in="[0]" split="," >{item}</for>
```
in为传入集合类参数，split分隔符，item为传入集合类参数里的值

注意 取for标记里的 item index size 这些循环参数时，要用外面要用大括号，区分外部参数和循环内参数

列一 批量插入

```
<sql id="batchInsertCustomer" >
INSERT INTO CRM_CUSTOMER (CUST_ID,CUSTOMER_NAME,CONTACTER_NAME,CONTACTER_PHONE,WEIXIN,QQ,CUSTOMER_ADDRESS,WANGWANG,CUSTOMER_AREA,BIRTHDAY) VALUES
    <for in="[0]" split="," vars="item" >
	(
	<clause >{#item.custId}</clause>
	<clause prepend="," nvl="''" >{#item.customerName}</clause>
	<clause prepend="," nvl="''" >{#item.contacterName}</clause>
	<clause prepend="," nvl="''" >{#item.contacterPhone}</clause>
	<clause prepend="," nvl="''" >{#item.weixin}</clause>
	<clause prepend="," nvl="''" >{#item.qq}</clause>
	<clause prepend="," nvl="''" >{#item.customerAddress}</clause>
	<clause prepend="," nvl="''" >{#item.wangwang}</clause>
	<clause prepend="," nvl="''" >{#item.customerArea}</clause>
	<clause prepend="," nvl="NULL" >{#item.birthday}</clause>
	)
    </for>
</sql>
```

列二 SELECT IN

```
<sql id="getUserRoles">
    select r.ROLE_ID,r.ROLE_NAME,ur.PUR_USER_ID from PMS_USER_ROLES ur inner join  PMS_ROLE r on r.ROLE_ID = ur.PUR_ROLE_ID
    <where>
        <clause prepend="and"> ur.PUR_USER_ID in (<for in="[0]" split="," >{item}</for>)</clause>
    </where>
</sql>
```