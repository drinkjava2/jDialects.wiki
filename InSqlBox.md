#### Use jDialects in jSqlBox
jSqlBox is a small ORM tool based on Apache-common-DbUtils and jDialects. To use jSqlBox, no need add jDialects's dependency in pom.xml because jSqlBox already included this dependency.  
Demo source code: 
```
public class Demo {

	@Table(name = "users")
	public static class User extends ActiveRecord {
		@UUID25
		@Id
		private String id;
		private String firstName;
		private String lastName;
		private Integer age;
                // Getter & setters 略
	}

	@Test
	public void doTest() {
		HikariDataSource ds = new HikariDataSource();// DataSource

		// H2 is a memory database
		ds.setDriverClassName("org.h2.Driver");
		ds.setJdbcUrl("jdbc:h2:mem:DBName;MODE=MYSQL;DB_CLOSE_DELAY=-1;TRACE_LEVEL_SYSTEM_OUT=0");
		ds.setUsername("sa");
		ds.setPassword("");

		SqlBoxContext ctx = new SqlBoxContext(ds);
                SqlBoxContext.setDefaultContext(ctx);

		String[] ddlArray = ctx.toDropAndCreateDDL(User.class);
		for (String ddl : ddlArray)
			ctx.quiteExecute(ddl);

		for (int i = 1; i <= 100; i++) {
			User u = new User();
			u.setFirstName("Foo" + i);
			u.setLastName("Bar" + i);
			u.setAge(i);
			u.insert();
		}
		Assert.assertEquals(100, ctx.nQueryForLong("select count(*) from users"));
		List<Map<String, Object>> users = ctx.nQuery(new MapListHandler(),
				ctx.paginate(2, 10, "select concat(firstName, ' ', lastName) as UserName, age from users where age>?"), 50);
		Assert.assertEquals(10, users.size());
		for (Map<String, Object> map : users)
			System.out.println("UserName=" + map.get("USERNAME") + ", age=" + map.get("AGE"));
		ds.close();
	}
}
```
Above demo used jDialects's DDL、pagination、function translate and jSqlBox's ActiveRecord。  
And same above demo can run on different databases only need change the DataSource setting.  
[Full source code of the demo](../blob/master/jdialects-demo/demo-jsqlbox/src/test/java/com/github/drinkjava2/demo/Demo.java)。