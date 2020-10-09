聚合标记，用通过主外键关联，把子查询的字段值聚合到，主表字段上输出。
聚合操作通过JAVA代码实现，不通过SQL的JOIN，适用于分页列表和详情页数据显示，不适用一次性返回大量数据，建议一次返回数据不要超过500条。

列一
```
<sql id="testQueryPmsUser" result="PmsUserQuery" >
    SELECT * FROM PMS_USER
    <where>
        <clause prepend="and" assert="!isNullOrEmpty([userName])" > USER_NAME = '[userName]' </clause>
    </where>
    <poly sqlId="getUserRoles" pkey="USER_ID" fkey="PUR_USER_ID" >
        <column name="ROLE_ID" alias="ROLE_IDS" op="join" split="," />
        <column name="ROLE_NAME" alias="ROLE_NAMES" op="join" split=" " />
    </poly>
</sql>

<!-- 获取用户的角色信息，做外部链接聚合用 -->
<sql id="getUserRoles">
    select r.ROLE_ID,r.ROLE_NAME,r.ROLE_CREATE_DATE,ur.PUR_USER_ID from PMS_USER_ROLES ur inner join  PMS_ROLE r on r.ROLE_ID = ur.PUR_ROLE_ID
    <where>
        <clause prepend="and"> ur.PUR_USER_ID in (<for in="[0]" split="," >{item}</for>)</clause>
    </where>
</sql>

Map<String,Object> condition = new HashMap();
List<PmsUserQuery> list = (List<PmsUserQuery>)dao.queryList("testQueryPmsUser",condition);
for(PmsUserQuery pmsUserQuery : list){
    System.out.println("{userName:\""+pmsUserQuery.getUserName()+"\",roleIds:\""+pmsUserQuery.getRoleIds()+"\",roldNames:\""+pmsUserQuery.getRoleNames()+"\"}");
}
执行结果
{userName:"测试1",roleIds:"3704,3705",roldNames:"角色1 角色2"}
{userName:"测试2",roleIds:"3704,3705",roldNames:"角色1 角色2"}
{userName:"测试3",roleIds:"3704,3705",roldNames:"角色1 角色2"}
```
