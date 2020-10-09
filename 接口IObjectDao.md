1.  **查询并返回实体对像集合** 
```
/**
 * 查询并返回实体对像集合
 * @param sqlId
 * @param conditions 条件数据
 * @return
 */
List<?> queryList(String sqlId,Object ... conditions);
```

代码示列
```
IObjectDao dao = new ObjectDao();
Map<String,Object> condition = new HashMap();
List<PmsUserQuery> list = (List<PmsUserQuery>)dao.queryList("testQueryPmsUser",condition);
for(PmsUserQuery pmsUserQuery : list){
    System.out.println("{userName:\""+pmsUserQuery.getUserName()+"\",roldNames:\""+pmsUserQuery.getRoleNames()+"\"}");
}
```

2.  **分页查询并返回实体对像集合** 
```
/**
 * 分页查询并返回实体对像集合
 * @param sqlId 查询数量的sqlId
 * @param page 分页对像
 * @param conditions 条件数据
 * @return
 */
IPageList<?> queryList(String sqlId, IPageSize page, Object ... conditions);
```

代码示列
```
IObjectDao dao = new ObjectDao();
IPageSize pageSize = new PageSize();
pageSize.setPageSize(2);
pageSize.setPageNum(2);
Map<String,Object> condition = new HashMap();
IPageList<PmsUser> userList= (IPageList<PmsUser>)dao.queryList("queryPmsUserList",pageSize,condition);
System.out.println("总数:"+userList.getTotal());
for(PmsUser pmsUser : userList){
	System.out.println("["+pmsUser.getUserName()+","+pmsUser.getUserAccount()+"]");
}

执行输出
总数:3
[测试3,TEST_3]
```

3.  **生成数据库主键ID** 
```
/**
 * 产生一个新的唯一id
 * @param tableName	表名
 * @return
 */
Long newId(String tableName);

/**
 * 产生一个新的唯一id
 * @param type 实体类
 * @return
 */
Long newId(Class<?> type);
```

代码示列
```
IObjectDao dao = new ObjectDao();
int newId1= dao.newId("PMS_USER").intValue();
int newId2 = dao.newId(PmsUser.class).intValue();

System.out.println(newId1);
System.out.println(newId2);
执行输出
1601
1602
```