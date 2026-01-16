# Plugin Template

This guide walks you through creating a Hytale server mod using the `plugin-template` included in this toolkit.

## Quick Start with AI

If you're using an LLM coding assistant (like Claude Code), you can use the `/init-mod` command to interactively scaffold a new mod project. This will:

- Prompt you for mod name, author, description, etc.
- Generate the full project structure with proper packages
- Create a main plugin class, example command, and event handler
- Set up `pom.xml` and `manifest.json` with your details

### Installing the Command

Copy `init-mod.md` from this repository to your LLM's commands folder:

**Claude Code:**
```bash
# Copy to your global commands folder
cp init-mod.md ~/.claude/commands/
```

Once installed, type `/init-mod` in your chat and follow the prompts.

---

## Manual Setup

## Requirements

- Java 25
- Maven (or use your IDE's built-in Maven support)

## Setup

### 1. Copy the Template

Copy the `plugin-template` folder to a new location for your mod:

```bash
cp -r plugin-template my-awesome-mod
cd my-awesome-mod
```

### 2. Update pom.xml

Edit `pom.xml` with your plugin's details:

```xml
<groupId>com.yourname</groupId>
<artifactId>my-awesome-mod</artifactId>
<version>1.0-SNAPSHOT</version>
```

### 3. Install Hytale Server JAR

Install the Hytale server JAR to your local Maven repository:

```bash
mvn install:install-file -Dfile="path/to/HytaleServer.jar" \
  -DgroupId=com.hypixel.hytale \
  -DartifactId=HytaleServer-parent \
  -Dversion=1.0-SNAPSHOT \
  -Dpackaging=jar
```

Replace `path/to/HytaleServer.jar` with the actual path to your Hytale server JAR.

**Typical location:** `<hytale-install>/server/HytaleServer.jar`

### 4. Build Your Plugin

```bash
mvn clean package
```

The compiled JAR will be in the `target/` folder.

## Project Structure

```
plugin-template/
├── pom.xml              # Maven configuration
└── src/
    └── main/
        └── java/        # Your plugin code goes here
```

## Next Steps

- Browse the [Javadocs](Setup#step-3-generate-javadocs) for API reference
- Use [Hytale RAG](Hytale-RAG) for AI-powered code search
- Check `/decompiled` for implementation examples
