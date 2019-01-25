要想实现自定义的用户管理，需要实现UserManager的接口
```java
public User getUser(String username, String password)
      throws UserManagerException;
public Role getRole(String roleName);
```
先来看这两个方法都是在哪里使用了，首先azkaban.webapp.servlet.LoginAbstractAzkabanServlet在用户登陆时，调用getUser方法获取用户信息，放在session中
```java
  private Session createSession(final String username, final String password, final String ip)
      throws UserManagerException, ServletException {
    final UserManager manager = getApplication().getUserManager();
    final User user = manager.getUser(username, password);

    final String randomUID = UUID.randomUUID().toString();
    final Session session = new Session(randomUID, user, ip);

    return session;
  }
```
在各种操作前都需要判断用户是否有这个权限去做这件事，例如类azkaban.webapp.servlet.LoginAbstractAzkabanServlet，这里用到了getRoles，就是单纯的获取用户属于的角色。
首先判断这个项目对这个用户是否有用户想要的权限（比如用户想read,write）,也就是project.hasPermission(user, type)方法。如果有return true。如果没有再看用户所属的角色，同样判断这个角色拥有的权限是否包含用户想要的权限（比如用户想read,write），如果有return true,否则return false。
```java
  protected boolean hasPermission(final Project project, final User user,
      final Permission.Type type) {
    final UserManager userManager = getApplication().getUserManager();
    if (project.hasPermission(user, type)) {
      return true;
    }

    for (final String roleName : user.getRoles()) {
      final Role role = userManager.getRole(roleName);
      if (role.getPermission().isPermissionSet(type)
          || role.getPermission().isPermissionSet(Permission.Type.ADMIN)) {
        return true;
      }
    }

    return false;
  }
```
UserManager的实现类XmlUserManager，在系统初始化时解析azkaban-users.xml文件，把user,group,role信息保存在内存中,每次getuser,getrole都是从内存中取。添加用户则必须重启web服务，才能更新


