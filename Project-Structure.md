### Setup
This document outlines the folder structure of a **Golang** project, initialized your module with the command:
```bash
# go mod init github.com/<account>/<repo-name>
go mod init github.com/jrfernandodasilva/golang-roadmap
```

### Structure files
```md
├── api/            # API documentation, such as Swagger files
├── build/          # Project build scripts
├── cmd/            # Main project executables/entrypoints
├── configs/        # Configuration files for different environments
├── docs/           # General project documentation
├── examples/       # Usage examples or specific parts of the code
├── internal/       # Private project code, not to be imported by other projects
├── pkg/            # Exportable and reusable code for other projects
├── scripts/        # Utility scripts for various tasks
├── test/           # Test code, including mocks and utilities
├── web/            # Web interface related files, assets, static images and files
├── website/        # Static site files documenting the project
docker-compose.yml  # Docker Compose configuration file
Dockerfile          # Docker configuration file for development
Dockerfile.prod     # Docker configuration file for production
go.mod              # File defining the project module and dependencies
Makefile            # File used by make to automate recurring tasks
```

### See too
- [[Github] Go Standards](https://github.com/golang-standards/project-layout)
- [[Youtube] Golang: Como organizar pastas e arquivos em projetos Go](https://youtu.be/OFud4iPuAH8?list=PL5aY_NrL1rjucQqO21QH8KclsLDYu1BIg)
