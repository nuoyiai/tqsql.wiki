连接标记，用通过主外键关联，把子查询的结果集通过主表对象的List属性上输出。
聚合操作通过JAVA代码实现，不通过SQL的JOIN，适用于分页列表和详情页数据显示，不适用一次性返回大量数据，建议一次返回数据不要超过500条。

例一 （输出到List字段）
```
<sql id="testQueryPmsUser" result="PmsUserQuery" >
    SELECT * FROM PMS_USER
    <where>
        <clause prepend="and" assert="!isNullOrEmpty([userName])" > USER_NAME = '[userName]' </clause>
    </where>
    <link sqlId="getUserRoles" pkey="USER_ID" fkey="PUR_USER_ID" column="USER_ROLES" />
</sql>

<!-- 获取用户的角色信息，做外部链接聚合用 -->
<sql id="getUserRoles">
    select r.ROLE_ID,r.ROLE_NAME,r.ROLE_CREATE_DATE,ur.PUR_USER_ID from PMS_USER_ROLES ur inner join  PMS_ROLE r on r.ROLE_ID = ur.PUR_ROLE_ID
    <where>
        <clause prepend="and"> ur.PUR_USER_ID in (<for in="[0]" split="," >{item}</for>)</clause>
    </where>
</sql>

IObjectDao dao = new ObjectDao();
Map<String,Object> condition = new HashMap();
List<PmsUserQuery> list = (List<PmsUserQuery>)dao.queryList("testQueryPmsUser",condition);
for(PmsUserQuery pmsUserQuery : list){
    System.out.println("{userName:\""+pmsUserQuery.getUserName()+"\"}");
    for(PmsRole role : pmsUserQuery.getRoleList()){
        System.out.println("    {roleId:"+role.getRoleId()+",roleName:\""+role.getRoleName()+"\",createTime:"+role.getRoleCreateDate()+"}");
    }
}

执行输出
{userName:"测试1"}
    {roleId:3704,roleName:"角色1",createTime:2020-05-16 17:30:19.0}
    {roleId:3705,roleName:"角色2",createTime:2020-05-16 17:30:19.0}
{userName:"测试2"}
    {roleId:3704,roleName:"角色1",createTime:2020-05-16 17:30:19.0}
    {roleId:3705,roleName:"角色2",createTime:2020-05-16 17:30:19.0}
{userName:"测试3"}
    {roleId:3704,roleName:"角色1",createTime:2020-05-16 17:30:19.0}
    {roleId:3705,roleName:"角色2",createTime:2020-05-16 17:30:19.0}
```

例二 （输出到role字段，只取子查询集合的第一条）
```
<class id="PmsUserQuery" name="tpsql.test.query.PmsUserQuery">
    <property name="roleIds" column="ROLE_IDS" />
    <property name="roleNames" column="ROLE_NAMES"/>
    <property name="roleList" column="USER_ROLES" />
    <property name="role" column="USER_ROLES" />
</class>

IObjectDao dao = new ObjectDao();
Map<String,Object> condition = new HashMap();
List<PmsUserQuery> list = (List<PmsUserQuery>)dao.queryList("testQueryPmsUser",condition);
for(PmsUserQuery pmsUserQuery : list){
    System.out.println("{userName:\""+pmsUserQuery.getUserName()+"\"}");
    System.out.println("    {roleId:"+pmsUserQuery.getRole().getRoleId()+",roleName:\""+pmsUserQuery.getRole().getRoleName()+"\"}");
}

执行输出
{userName:"测试1"}
    {roleId:3704,roleName:"角色1"}
{userName:"测试2"}
    {roleId:3704,roleName:"角色1"}
{userName:"测试3"}
    {roleId:3704,roleName:"角色1"}
```