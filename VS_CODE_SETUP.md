# VS Code Setup Guide for Spring Boot Project

## 🚨 **If you see "non-project file" errors:**

This guide will fix the Java project recognition issue in VS Code.

## 🔧 **Step-by-Step Fix:**

### 1. **Install Required Extensions**
- Open VS Code Extensions panel (`Ctrl+Shift+X`)
- Install these extensions:
  - **Extension Pack for Java** (by Microsoft)
  - **Spring Boot Dashboard** (by Microsoft)
  - **Maven for Java** (by Microsoft)

### 2. **Reload VS Code**
- Press `Ctrl+Shift+P`
- Type "Developer: Reload Window"
- Press Enter

### 3. **Wait for Java Language Server**
- Look at the bottom right corner
- Wait for "Java Language Server" to finish loading
- This may take 1-2 minutes on first run

### 4. **Force Project Import**
- Press `Ctrl+Shift+P`
- Type "Java: Import Java projects into workspace"
- Press Enter
- Select your project folder

### 5. **Check Java Project Explorer**
- Open Java Projects panel (left sidebar)
- You should see "demo" project with proper structure

## 🆘 **If Still Not Working:**

### **Method 1: Command Palette Commands**
```bash
Ctrl+Shift+P → "Java: Clean Java Language Server Workspace"
Ctrl+Shift+P → "Java: Restart Java Language Server"
```

### **Method 2: Delete and Recreate**
1. Close VS Code
2. Delete `.vscode` folder
3. Delete `.classpath` and `.project` files
4. Reopen VS Code
5. Let it auto-detect Java project

### **Method 3: Manual Project Setup**
1. Press `Ctrl+Shift+P`
2. Type "Java: Configure Java Runtime"
3. Set Java 17 as default
4. Restart VS Code

## 📋 **Required VS Code Extensions:**

```json
{
    "recommendations": [
        "vscjava.vscode-java-pack",
        "vscjava.vscode-spring-boot-dashboard",
        "vscjava.vscode-spring-initializr",
        "vscjava.vscode-maven",
        "redhat.java"
    ]
}
```

## 🔍 **Verify Project Recognition:**

After setup, you should see:
- ✅ No "non-project file" errors
- ✅ Java files show proper syntax highlighting
- ✅ IntelliSense works (autocomplete, etc.)
- ✅ Java Projects panel shows your project
- ✅ Maven panel shows dependencies

## 🚀 **Running the Application:**

Once project is recognized:
1. **Tasks**: `Ctrl+Shift+P` → "Tasks: Run Task" → "Maven: Clean and Run"
2. **Debug**: `F5` → Select "Launch Spring Boot App"
3. **Terminal**: `mvn clean spring-boot:run`

## 📞 **Still Having Issues?**

1. Check Java installation: `java -version`
2. Check Maven installation: `mvn -version`
3. Ensure Java 17+ is installed
4. Restart VS Code completely
5. Check VS Code Java extension logs

---

**Your project should now be fully recognized by VS Code! 🎉**
