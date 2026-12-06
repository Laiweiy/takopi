

## Performance: Avoiding N+1

The #1 performance issue we see — here's how to prevent it.

### ❌ Bad (N+1)
```java
List<User> users = userRepo.findAll();
for (User u : users) {
    List<Post> posts = postRepo.findByUserId(u.getId());  // N queries!
}
```

### ✅ Good (JOIN FETCH)
```java
@EntityGraph(attributePaths = {"posts"})
List<User> users = userRepo.findAllWithPosts();
```

### ✅ Good (Batch query)
```java
List<String> ids = users.stream().map(User::getId).toList();
Map<String, List<Post>> postsByUser = postRepo.findByUserIdIn(ids)
    .stream().collect(groupingBy(Post::getUserId));
```

### Detect N+1 in dev
Enable Hibernate statistics and watch for `PrepareStatement` count exceeding expected.
We also have an `@NPlusOneDetector` aspect — look for it in `dev` profile logs.
