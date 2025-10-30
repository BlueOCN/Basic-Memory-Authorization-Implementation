# Memory Authorization

In-memory authorization in Spring Boot Security refers to defining users, roles, and access permissions directly within the application's configuration instead of using an external database or user store. This approach is commonly used for testing, development, or simple applications where persistent storage isn't required.

## How It Works:

### User Details and Roles: 
Users and their roles are stored in memory instead of a database.

### Authentication: 
Spring Security verifies credentials against the configured in-memory user list.

### Authorization: 
Users are granted access based on roles and permissions assigned in memory.

## Implementation

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/admin").hasRole("ADMIN")
            .requestMatchers("/user").hasRole("USER")
            .anyRequest().authenticated()
        )
        .formLogin(withDefaults())
        .logout(withDefaults());
    
    return http.build();
}

@Bean
public UserDetailsService userDetailsService() {
    UserDetails admin = User.withUsername("admin")
        .password("{noop}password") // NoOpPasswordEncoder for simplicity (use BCrypt in real apps)
        .roles("ADMIN")
        .build();

    UserDetails user = User.withUsername("user")
        .password("{noop}password")
        .roles("USER")
        .build();

    return new InMemoryUserDetailsManager(admin, user);
}
```

## When to use ?

- For testing authentication flows without setting up a database.

- In basic applications where persistent user storage isn't necessary.

- When quickly prototyping security configurations.