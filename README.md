# 40k-paint-scheme-manager

App to manage paint schemes and apply them to models. Retrieval of paint schemes can be individually or by faction. Any updates to paint schemes will be secured by API key

## Tech Stack

- Javascript/Node.js backend - Node 22 LTS
- Express js for the backend server
- To start leverage a json paint-schemes.json as data source. For production, we'll use MongoDB for the database (with Mongoose ODM)
- React for frontend if UI components are needed

## Source Code Structure

- Organize code using clean architectural patterns
- Implement proper separation of concerns (routes, controllers, services, models)
- Include error handling middleware
- Maintain a .gitignore file

## Testing Requirements

- Unit tests for all services and controllers using jest
- Integration tests for API endpoints
- Mocking for external dependencies
- Achieve at least 80% code coverage
- Include Github Actions workflow for running tests

## Documentation

- Add JSDoc comments for all functions and classes
- Update README.md with setup instructions, testing instruction, and deployment guide
- Include inline comments for complex logic

## CI/CD Pipeline

Create GitHub Actions workflow files that:

- Run linting and tests
- Build and publish a Docker container to Github Container Registry (GHCR)
- Deploy the container from GHCR to the Azure App service using the GitHub Secret AZURE_WEBAPP_PUBLISH_PROFILE
- The workflow runs either when a change is merged to the main branch, or manually (on dispatch)

## Additional Requirements

- Follow best practices for Node.js development
- Ensure code is production ready and scalable
- Include a Dockerfile that is optimized for Node.js applications
- Add health check endpoint for monitoring
- Implement graceful shutdown handling

## Notes

- Data is stored in paint-schemes.json for demo/dev only
- For production, integrate MongoDB as described in the README.md
- All code is documented with JSDoc
- See paint-scheme-management-spec.yaml for the full API spec
