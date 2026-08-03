# Package Structure

The project follows a domain-based package organization.

Each business capability owns its own:

- Controller
- Service
- Repository
- Entity
- DTO

This approach improves maintainability and scalability compared to organizing the project by technical layers.

## The package structure is as follows:

```
com.sarapranavit.eip
├── identity
├── organization
├── user
├── role
├── permission
├── security
├── common
└── config
```