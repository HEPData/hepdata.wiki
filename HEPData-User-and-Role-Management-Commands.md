# Accounts CLI Commands

## Role Management

### Creating a user.
```
hepdata users create me@emailprovider.com --password hello1 -a
```

### Creating a role.

```
# Create a coordinator role
hepdata roles create coordinator
# Create an admin role
hepdata roles create admin
```

### Assign a role to a user.
```
hepdata roles add me@emailprovider.com coordinator
hepdata roles add me@emailprovider.com admin
```