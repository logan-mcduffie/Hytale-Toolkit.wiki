# Setup Guide

Before using this toolkit, you need to generate the decompiled source code and documentation locally. This is required due to [Hytale's EULA](https://hytale.com/eula) which prohibits distribution of game source code.

## Prerequisites

- Java 25 or later
- At least 8GB of available RAM
- Hytale installed on your system

## Step 1: Decompile the Server

Run Vineflower to decompile the Hytale server JAR. Replace `<path-to-your-hytale-install>` with your Hytale installation directory.

**Typical install location:** `C:\Users\<username>\AppData\Roaming\Hytale\install\release\package\game\latest`

### Windows (PowerShell)

```powershell
java -Xmx8G -jar tools/vineflower.jar -iec=1 -iib=1 -bsm=1 -dcl=1 -e=tools/annotations.jar "<path-to-your-hytale-install>/server/HytaleServer.jar" decompiled
```

### Linux/Mac

```bash
java -Xmx8G -jar tools/vineflower.jar -iec=1 -iib=1 -bsm=1 -dcl=1 -e=tools/annotations.jar "<path-to-your-hytale-install>/server/HytaleServer.jar" decompiled
```

This creates the `/decompiled` folder with the full server source code.

## Step 2: Fix Decompilation Artifacts

Fix assertion-related decompilation issues that would prevent javadoc generation:

```bash
python fix-assertions.py
```

This fixes `<unrepresentable>` tokens in the decompiled source.

## Step 3: Generate Javadocs

Generate searchable API documentation from the decompiled source:

### Windows (PowerShell)

```powershell
javadoc -d docs -sourcepath decompiled -subpackages com.hypixel -classpath tools/annotations.jar -quiet -Xdoclint:none --ignore-source-errors
```

### Linux/Mac

```bash
javadoc -d docs -sourcepath decompiled -subpackages com.hypixel -classpath tools/annotations.jar -quiet -Xdoclint:none --ignore-source-errors
```

This creates the `/docs` folder. Open `docs/index.html` in a browser to view the documentation.

> **Note:** The `--ignore-source-errors` flag allows javadoc to generate documentation despite errors in third-party library code.

## What You Get

After completing setup:

- **`/decompiled`** - Full server source code to browse and search
- **`/docs`** - Searchable Javadocs (open `index.html` in your browser)

## Next Steps

- Browse the Javadocs for API reference
- Set up [Hytale RAG](Hytale-RAG) for AI-powered code search
- Start a mod with the [Plugin Template](Plugin-Template)

