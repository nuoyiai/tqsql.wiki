 **此数据类型是参考c#.net里的DataTable用java改写,主要用于接收jdbc返回的结果数据和列信息的封装** 
1. 列一
```
DataTable dataTable = new DataTable();
dataTable.addColumn("NAME","AGE","SEX");
dataTable.newRow().set("NAME","小李").set("AGE",30).set("SEX","男");
dataTable.newRow().set("NAME","小红").set("AGE",25).set("SEX","女");

for(DataRow row : dataTable){
     System.out.println(row);
}

执行输出
[小李,30,男]
[小红,25,女]
```

2. 列二
``` 
IDataDao dao = new DataDao();
DataTable dataTable = dao.queryData("queryPmsRoleList");
for(DataRow row : dataTable){
    System.out.println("["+row.get("ROLE_ID")+","+row.get("ROLE_NAME")+"]");
}

<!-- 查询角色 -->
<sql id="queryPmsRoleList" >
SELECT * FROM PMS_ROLE 
    <where>
        <clause prepend="and" assert="!isNull([roleType])" > ROLE_TYPE = [roleType] </clause>
        <clause prepend="and" assert="!isNullOrEmpty([roleName])" > ROLE_NAME = '[roleName]' </clause>
        <clause prepend="and" assert="!isNull([roleSortNo])" > ROLE_SORT_NO = [roleSortNo] </clause>
        <clause prepend="and" assert="!isNullOrEmpty([roleRemark])" > ROLE_REMARK = '[roleRemark]' </clause>
        <clause parent="DateSpan" params="ROLE_CREATE_DATE,roleCreateDate,roleCreateDateEnd" ></clause>
        <clause parent="DateSpan" params="ROLE_UPDATE_DATE,roleUpdateDate,roleUpdateDateEnd" ></clause>
        <clause prepend="and" assert="!isNull([roleCreateUser])" > ROLE_CREATE_USER = [roleCreateUser] </clause>
        <clause prepend="and" assert="!isNull([roleUpdateUser])" > ROLE_UPDATE_USER = [roleUpdateUser] </clause>
    </where>
</sql>

执行输出
[1504,角色1]
[1505,角色2]
```