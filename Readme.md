# Integrated Softeware Development Skill Course

## Run Taco Cloud

From the repository root, build and install the multi-module project:

```powershell
.\mvnw.cmd clean install
```

Then start the application module:

```powershell
.\mvnw.cmd -pl taco-cloud spring-boot:run
```

The reactor contains `tacocloud-domain`, `tacocloud-data`, and `taco-cloud`.

