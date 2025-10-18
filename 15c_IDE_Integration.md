# Tag 15c: Moderne IDE Integration - Professionelle Z80 Entwicklung
## VS Code, CLion & Eclipse für FPGA TRS-80 Debugging

### 🎯 Lernziele
- Komplette IDE-Setups für Z80 Cross-Development
- Visual Studio Code C/C++ Extension für Z80
- CLion mit Custom Toolchain Integration
- Eclipse CDT für größere Z80 Projekte
- Real-time Debug Dashboards und Memory Viewer
- Automated Testing und CI/CD für Retro-Computing

### 📚 Professional Development Environment

#### Warum moderne IDEs für Z80?
Moderne IDEs bieten **massive Produktivitätsvorteile** auch für Retro-Computing:

**Professional Features:**
- **IntelliSense** - Code-Completion für Z80 Assembly
- **Syntax Highlighting** - Farbcodierung für bessere Lesbarkeit
- **Integrated Debugging** - Hardware-Breakpoints direkt im Editor
- **Project Management** - Komplexe Multi-File Projekte
- **Version Control** - Git Integration für Team-Entwicklung
- **Build Systems** - Automatisierte Compilation und Deployment

**Team Development:**
- **Code Reviews** - Pull Requests für Z80 Assembly
- **Documentation** - Integrierte Markdown-Dokumentation
- **Testing Frameworks** - Unit Tests für Z80 Code
- **CI/CD Pipelines** - Automatisierte FPGA-Deployment

### 💻 Visual Studio Code Setup für Z80

#### VS Code Extensions Installation
```bash
# Essential Extensions für Z80 Development
code --install-extension ms-vscode.cpptools           # C/C++ IntelliSense
code --install-extension ms-vscode.cmake-tools        # CMake support
code --install-extension webfreak.debug               # Native Debug support
code --install-extension ms-vscode.hexeditor          # Hex Editor für binaries
code --install-extension alefragnani.project-manager  # Project management
code --install-extension gruntfuggly.todo-tree       # TODO tracking
code --install-extension yzhang.markdown-all-in-one  # Documentation
code --install-extension eamodio.gitlens             # Advanced Git features

# Optional: Assembly-specific extensions
code --install-extension 13xforever.language-x86-64-assembly
code --install-extension maziac.asm-code-lens

echo "VS Code Extensions installed for Z80 development"
```

#### Workspace Configuration
```json
// .vscode/settings.json - Z80 Development Environment
{
    "files.associations": {
        "*.asm": "asm-collection",
        "*.z80": "asm-collection", 
        "*.inc": "asm-collection",
        "*.lst": "plaintext",
        "*.map": "plaintext",
        "*.bin": "hexEditor.hexEdit"
    },
    
    "editor.rulers": [80],
    "editor.insertSpaces": true,
    "editor.tabSize": 4,
    "editor.detectIndentation": false,
    
    // Assembly-specific settings
    "asm-code-lens.enableCodeLenses": true,
    "asm-code-lens.assembler": "z80asm",
    
    // File watching for auto-reload
    "files.watcherExclude": {
        "**/build/**": true,
        "**/*.bin": true,
        "**/*.hex": true,
        "**/*.lst": true
    },
    
    // Terminal configuration
    "terminal.integrated.env.linux": {
        "PATH": "/opt/z80-toolchain/bin:${env:PATH}",
        "Z80_TOOLCHAIN": "/opt/z80-toolchain"
    },
    
    // C/C++ configuration für Mixed C/Assembly
    "C_Cpp.default.compilerPath": "/opt/z80-toolchain/bin/z80-unknown-elf-gcc",
    "C_Cpp.default.cStandard": "c99",
    "C_Cpp.default.cppStandard": "c++11",
    "C_Cpp.default.intelliSenseMode": "gcc-x64",
    
    // Build system
    "cmake.configureOnOpen": true,
    "cmake.buildDirectory": "${workspaceFolder}/build",
    
    // Git integration
    "git.ignoreLimitWarning": true,
    "gitlens.codeLens.enabled": true
}
```

#### Tasks Configuration
```json
// .vscode/tasks.json - Build Tasks für Z80
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build Z80 Project",
            "type": "shell",
            "command": "make",
            "args": ["all"],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "shared"
            },
            "problemMatcher": {
                "fileLocation": ["relative", "${workspaceFolder}"],
                "pattern": {
                    "regexp": "^(.*):(\\d+):(\\d+):\\s+(warning|error):\\s+(.*)$",
                    "file": 1,
                    "line": 2,
                    "column": 3,
                    "severity": 4,
                    "message": 5
                }
            }
        },
        {
            "label": "Flash to FPGA",
            "type": "shell",
            "command": "openFPGALoader",
            "args": [
                "-b", "ulx3s",
                "${workspaceFolder}/build/trs80_system.bit"
            ],
            "group": "build",
            "dependsOn": "Build Z80 Project",
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": true,
                "panel": "shared"
            }
        },
        {
            "label": "Upload Program to TRS-80",
            "type": "shell", 
            "command": "python3",
            "args": [
                "${workspaceFolder}/tools/upload_program.py",
                "${workspaceFolder}/build/program.bin",
                "/dev/ttyUSB0"
            ],
            "group": "build",
            "dependsOn": "Build Z80 Project"
        },
        {
            "label": "Start GDB Server",
            "type": "shell",
            "command": "${workspaceFolder}/tools/gdb_server_fpga.sh",
            "isBackground": true,
            "group": "build",
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "dedicated"
            },
            "problemMatcher": []
        },
        {
            "label": "Run Unit Tests",
            "type": "shell",
            "command": "python3",
            "args": [
                "${workspaceFolder}/tests/run_tests.py"
            ],
            "group": "test"
        },
        {
            "label": "Generate Documentation",
            "type": "shell",
            "command": "doxygen",
            "args": ["Doxyfile"],
            "group": "build"
        }
    ]
}
```

#### Advanced Debugging Configuration
```json
// .vscode/launch.json - Advanced Z80 Debugging
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug Z80 with Hardware Breakpoints",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/program.elf",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "console": "integratedTerminal",
            "MIMode": "gdb",
            "miDebuggerPath": "/opt/z80-toolchain/bin/z80-unknown-elf-gdb",
            "miDebuggerServerAddress": "localhost:3333",
            "setupCommands": [
                {
                    "description": "Load debug symbols",
                    "text": "symbol-file ${workspaceFolder}/build/program.elf",
                    "ignoreFailures": false
                },
                {
                    "description": "Set Z80 architecture",
                    "text": "set architecture z80",
                    "ignoreFailures": false
                },
                {
                    "description": "Load debug init script",
                    "text": "source ${workspaceFolder}/debug_init.gdb",
                    "ignoreFailures": true
                },
                {
                    "description": "Set memory map",
                    "text": "mem 0x0000 0x2FFF ro",
                    "ignoreFailures": true
                },
                {
                    "description": "Set RAM region",
                    "text": "mem 0x4000 0x7FFF rw",
                    "ignoreFailures": true
                }
            ],
            "customLaunchSetupCommands": [
                {
                    "text": "monitor reset"
                },
                {
                    "text": "load"
                }
            ],
            "preLaunchTask": "Start GDB Server"
        },
        {
            "name": "Attach to Running TRS-80",
            "type": "cppdbg",
            "request": "attach",
            "program": "${workspaceFolder}/build/program.elf",
            "MIMode": "gdb",
            "miDebuggerPath": "/opt/z80-toolchain/bin/z80-unknown-elf-gdb",
            "miDebuggerServerAddress": "localhost:3333",
            "setupCommands": [
                {
                    "text": "set architecture z80"
                },
                {
                    "text": "symbol-file ${workspaceFolder}/build/program.elf"
                }
            ]
        },
        {
            "name": "Debug Specific Function",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/program.elf",
            "MIMode": "gdb",
            "miDebuggerPath": "/opt/z80-toolchain/bin/z80-unknown-elf-gdb",
            "miDebuggerServerAddress": "localhost:3333",
            "setupCommands": [
                {
                    "text": "set architecture z80"
                },
                {
                    "text": "symbol-file ${workspaceFolder}/build/program.elf"
                },
                {
                    "text": "break main"
                },
                {
                    "text": "break ${input:functionName}"
                }
            ]
        }
    ],
    "inputs": [
        {
            "id": "functionName",
            "description": "Function name to debug",
            "default": "interrupt_handler",
            "type": "promptString"
        }
    ]
}
```

#### Custom VS Code Extension für Z80
```typescript
// extension.ts - Custom Z80 Support Extension
import * as vscode from 'vscode';

export function activate(context: vscode.ExtensionContext) {
    console.log('Z80 Development Extension activated');

    // Register Z80 Assembly Language Provider
    const z80Provider = new Z80IntelliSenseProvider();
    vscode.languages.registerCompletionItemProvider('asm-collection', z80Provider);

    // Register Z80 Hover Provider
    vscode.languages.registerHoverProvider('asm-collection', new Z80HoverProvider());

    // Register commands
    let disposable = vscode.commands.registerCommand('z80dev.uploadToFPGA', () => {
        uploadToFPGA();
    });
    context.subscriptions.push(disposable);

    // Status bar item
    const statusBarItem = vscode.window.createStatusBarItem(
        vscode.StatusBarAlignment.Left, 100
    );
    statusBarItem.text = "$(chip) TRS-80 FPGA";
    statusBarItem.tooltip = "TRS-80 FPGA Development";
    statusBarItem.command = 'z80dev.showStatus';
    statusBarItem.show();
    context.subscriptions.push(statusBarItem);
}

class Z80IntelliSenseProvider implements vscode.CompletionItemProvider {
    provideCompletionItems(
        document: vscode.TextDocument,
        position: vscode.Position
    ): vscode.CompletionItem[] {
        
        const z80Instructions = [
            'LD', 'ADD', 'SUB', 'AND', 'OR', 'XOR', 'CP', 'INC', 'DEC',
            'JP', 'JR', 'CALL', 'RET', 'PUSH', 'POP', 'EX', 'EXX',
            'DJNZ', 'NOP', 'HALT', 'DI', 'EI', 'IM', 'RST', 'IN', 'OUT'
        ];

        const z80Registers = [
            'A', 'B', 'C', 'D', 'E', 'H', 'L', 'AF', 'BC', 'DE', 'HL',
            'SP', 'IX', 'IY', 'I', 'R', '(HL)', '(BC)', '(DE)', '(SP)'
        ];

        const completions: vscode.CompletionItem[] = [];

        // Add instruction completions
        z80Instructions.forEach(instruction => {
            const item = new vscode.CompletionItem(instruction, vscode.CompletionItemKind.Function);
            item.detail = `Z80 Instruction: ${instruction}`;
            item.documentation = new vscode.MarkdownString(`Z80 instruction **${instruction}**`);
            completions.push(item);
        });

        // Add register completions
        z80Registers.forEach(register => {
            const item = new vscode.CompletionItem(register, vscode.CompletionItemKind.Variable);
            item.detail = `Z80 Register: ${register}`;
            completions.push(item);
        });

        return completions;
    }
}

class Z80HoverProvider implements vscode.HoverProvider {
    provideHover(
        document: vscode.TextDocument,
        position: vscode.Position
    ): vscode.Hover | undefined {
        
        const range = document.getWordRangeAtPosition(position);
        const word = document.getText(range);

        const instructionHelp: { [key: string]: string } = {
            'LD': 'Load data from source to destination\n\nExample: `LD A, B` - Load register B into register A',
            'ADD': 'Add source to accumulator\n\nExample: `ADD A, B` - Add register B to accumulator A',
            'JP': 'Jump to address\n\nExample: `JP 1000H` - Jump to address 1000H',
            'CALL': 'Call subroutine\n\nExample: `CALL SUBROUTINE` - Call subroutine at label',
            'RET': 'Return from subroutine\n\nExample: `RET` - Return to caller'
        };

        if (instructionHelp[word.toUpperCase()]) {
            const markdown = new vscode.MarkdownString(instructionHelp[word.toUpperCase()]);
            return new vscode.Hover(markdown);
        }

        return undefined;
    }
}

async function uploadToFPGA() {
    const terminal = vscode.window.createTerminal('Z80 Upload');
    terminal.sendText('make flash');
    terminal.show();
    
    vscode.window.showInformationMessage('Uploading to FPGA TRS-80...');
}
```

### 🔧 CLion Professional Setup

#### CMake Toolchain für Z80
```cmake
# cmake/Z80Toolchain.cmake - Professional Z80 Toolchain
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR z80)

# Toolchain Configuration
set(Z80_TOOLCHAIN_PATH "/opt/z80-toolchain")
set(CMAKE_FIND_ROOT_PATH ${Z80_TOOLCHAIN_PATH})

# Compilers
set(CMAKE_C_COMPILER "${Z80_TOOLCHAIN_PATH}/bin/z80-unknown-elf-gcc")
set(CMAKE_CXX_COMPILER "${Z80_TOOLCHAIN_PATH}/bin/z80-unknown-elf-g++")
set(CMAKE_ASM_COMPILER "${Z80_TOOLCHAIN_PATH}/bin/z80-unknown-elf-as")

# Tools
set(CMAKE_OBJCOPY "${Z80_TOOLCHAIN_PATH}/bin/z80-unknown-elf-objcopy")
set(CMAKE_OBJDUMP "${Z80_TOOLCHAIN_PATH}/bin/z80-unknown-elf-objdump")
set(CMAKE_SIZE "${Z80_TOOLCHAIN_PATH}/bin/z80-unknown-elf-size")
set(CMAKE_DEBUGGER "${Z80_TOOLCHAIN_PATH}/bin/z80-unknown-elf-gdb")

# Compiler flags
set(CMAKE_C_FLAGS_INIT "-Os -fno-builtin -fno-stack-protector")
set(CMAKE_CXX_FLAGS_INIT "-Os -fno-builtin -fno-exceptions -fno-rtti")
set(CMAKE_ASM_FLAGS_INIT "--defsym __z80=1")

# Linker flags
set(CMAKE_EXE_LINKER_FLAGS_INIT "-nostdlib -nostartfiles")

# Search paths
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

# TRS-80 specific definitions
add_definitions(-D__TRS80__ -D__Z80__)
```

#### CLion Project Configuration
```cmake
# CMakeLists.txt - CLion Project für TRS-80 Development
cmake_minimum_required(VERSION 3.20)

# Set toolchain before project()
set(CMAKE_TOOLCHAIN_FILE "${CMAKE_SOURCE_DIR}/cmake/Z80Toolchain.cmake")

project(TRS80_FPGA_Project C ASM)

# Project properties
set(CMAKE_C_STANDARD 99)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)  # For CLion IntelliSense

# Build configuration
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

# Source organization
set(SOURCE_DIR "${CMAKE_SOURCE_DIR}/src")
set(INCLUDE_DIR "${CMAKE_SOURCE_DIR}/include")
set(ASM_DIR "${CMAKE_SOURCE_DIR}/asm")
set(TOOLS_DIR "${CMAKE_SOURCE_DIR}/tools")

# Include directories
include_directories(${INCLUDE_DIR})

# Source files
file(GLOB_RECURSE C_SOURCES "${SOURCE_DIR}/*.c")
file(GLOB_RECURSE ASM_SOURCES "${ASM_DIR}/*.asm" "${ASM_DIR}/*.s")
file(GLOB_RECURSE HEADERS "${INCLUDE_DIR}/*.h")

# Libraries
add_subdirectory(lib/z80_runtime)
add_subdirectory(lib/trs80_bios)

# Main executable
add_executable(trs80_program
    ${C_SOURCES}
    ${ASM_SOURCES}
    ${HEADERS}
)

# Link libraries
target_link_libraries(trs80_program
    z80_runtime
    trs80_bios
)

# Linker script
set_target_properties(trs80_program PROPERTIES
    LINK_FLAGS "-T ${CMAKE_SOURCE_DIR}/linker/trs80_memory.ld -Wl,-Map=${CMAKE_BINARY_DIR}/trs80_program.map"
)

# Custom targets for binary generation
add_custom_command(TARGET trs80_program POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:trs80_program> ${CMAKE_BINARY_DIR}/trs80_program.bin
    COMMAND ${CMAKE_OBJCOPY} -O ihex $<TARGET_FILE:trs80_program> ${CMAKE_BINARY_DIR}/trs80_program.hex
    COMMAND ${CMAKE_OBJDUMP} -D $<TARGET_FILE:trs80_program> > ${CMAKE_BINARY_DIR}/trs80_program.dis
    COMMAND ${CMAKE_SIZE} $<TARGET_FILE:trs80_program>
    COMMENT "Generating binary files and disassembly"
)

# FPGA bitstream target
add_custom_target(fpga_bitstream
    COMMAND yosys -s ${CMAKE_SOURCE_DIR}/fpga/synthesis.ys
    COMMAND nextpnr-ecp5 --85k --package CABGA381 --speed 6 --json trs80_system.json --lpf ${CMAKE_SOURCE_DIR}/fpga/ulx3s_v20.lpf --textcfg trs80_system.config
    COMMAND ecppack --compress --freq 62.0 trs80_system.config trs80_system.bit
    WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
    COMMENT "Building FPGA bitstream"
)

# Flash to FPGA target
add_custom_target(flash
    COMMAND openFPGALoader -b ulx3s ${CMAKE_BINARY_DIR}/trs80_system.bit
    DEPENDS fpga_bitstream
    COMMENT "Flashing to FPGA"
)

# Upload program target
add_custom_target(upload
    COMMAND python3 ${TOOLS_DIR}/upload_program.py ${CMAKE_BINARY_DIR}/trs80_program.bin /dev/ttyUSB0
    DEPENDS trs80_program
    COMMENT "Uploading program to TRS-80"
)

# Testing targets
enable_testing()
add_subdirectory(tests)

# Documentation target
find_package(Doxygen)
if(DOXYGEN_FOUND)
    configure_file(${CMAKE_SOURCE_DIR}/doc/Doxyfile.in ${CMAKE_BINARY_DIR}/Doxyfile @ONLY)
    add_custom_target(docs
        ${DOXYGEN_EXECUTABLE} ${CMAKE_BINARY_DIR}/Doxyfile
        WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
        COMMENT "Generating API documentation with Doxygen"
    )
endif()

# Install targets
install(FILES ${CMAKE_BINARY_DIR}/trs80_program.bin 
        DESTINATION bin)
install(FILES ${CMAKE_BINARY_DIR}/trs80_system.bit
        DESTINATION bitstream)
```

#### CLion Run/Debug Configurations
```xml
<!-- .idea/runConfigurations/Debug_TRS_80_FPGA.xml -->
<component name="ProjectRunConfigurationManager">
  <configuration default="false" name="Debug TRS-80 FPGA" type="GDBRemoteDebugType" factoryName="GDB Remote Debug">
    <Target>
      <option name="EXECUTABLE_PATH" value="$PROJECT_DIR$/build/trs80_program.elf" />
      <option name="PROGRAM_PARAMETERS" value="" />
      <option name="PASS_PARENT_ENVS" value="true" />
      <option name="RUN_PATH" value="$PROJECT_DIR$" />
    </Target>
    <RemoteDebugger>
      <option name="hostname" value="localhost" />
      <option name="port" value="3333" />
      <option name="pathMappings">
        <PathMapping>
          <option name="localPath" value="$PROJECT_DIR$" />
          <option name="remotePath" value="$PROJECT_DIR$" />
        </PathMapping>
      </PathMapping>
    </RemoteDebugger>
    <InitCommands>
      <line>set architecture z80</line>
      <line>symbol-file $PROJECT_DIR$/build/trs80_program.elf</line>
      <line>source $PROJECT_DIR$/debug_init.gdb</line>
      <line>monitor reset</line>
      <line>load</line>
    </InitCommands>
    <method v="2">
      <option name="CLION.COMPOUND.BUILD" enabled="true" />
    </method>
  </configuration>
</component>
```

### 🧪 Eclipse CDT für Enterprise-Entwicklung

#### Eclipse CDT Project Setup
```xml
<!-- .project - Eclipse Project Configuration -->
<?xml version="1.0" encoding="UTF-8"?>
<projectDescription>
    <name>TRS80_FPGA_Development</name>
    <comment>Professional TRS-80 FPGA Development Project</comment>
    <projects>
    </projects>
    <buildSpec>
        <buildCommand>
            <name>org.eclipse.cdt.managedbuilder.core.genmakebuilder</name>
            <triggers>clean,full,incremental,</triggers>
            <arguments>
            </arguments>
        </buildCommand>
        <buildCommand>
            <name>org.eclipse.cdt.managedbuilder.core.ScannerConfigBuilder</name>
            <triggers>full,incremental,</triggers>
            <arguments>
            </arguments>
        </buildCommand>
    </buildSpec>
    <natures>
        <nature>org.eclipse.cdt.core.cnature</nature>
        <nature>org.eclipse.cdt.core.ccnature</nature>
        <nature>org.eclipse.cdt.managedbuilder.core.managedBuildNature</nature>
        <nature>org.eclipse.cdt.managedbuilder.core.ScannerConfigNature</nature>
    </natures>
</projectDescription>
```

#### Custom Toolchain Definition
```xml
<!-- plugin.xml - Custom Z80 Toolchain für Eclipse -->
<?xml version="1.0" encoding="UTF-8"?>
<plugin>
   <extension point="org.eclipse.cdt.managedbuilder.core.toolChains">
      <toolChain
            id="z80.toolchain"
            name="Z80 Cross Toolchain"
            osList="linux,win32,macosx"
            archList="all"
            errorParserIds="org.eclipse.cdt.core.GmakeErrorParser;org.eclipse.cdt.core.GCCErrorParser"
            scannerConfigDiscoveryProfileId="z80.scannerconfig">
         
         <tool
               id="z80.compiler.c"
               name="Z80 C Compiler"
               commandLinePattern="${COMMAND} ${FLAGS} ${OUTPUT_FLAG}${OUTPUT_PREFIX}${OUTPUT} ${INPUTS}"
               command="z80-unknown-elf-gcc"
               outputFlag="-o">
            <inputType
                  id="z80.compiler.c.input"
                  sources="C_SOURCE"
                  dependencyCalculator="org.eclipse.cdt.managedbuilder.core.DefaultGCCDependencyCalculator2">
            </inputType>
         </tool>
         
         <tool
               id="z80.assembler"
               name="Z80 Assembler"
               command="z80-unknown-elf-as"
               outputFlag="-o">
            <inputType
                  id="z80.assembler.input"
                  sources="ASM_SOURCE">
            </inputType>
         </tool>
         
         <tool
               id="z80.linker"
               name="Z80 Linker"
               command="z80-unknown-elf-ld"
               outputFlag="-o">
            <inputType
                  id="z80.linker.input"
                  sources="OBJ">
            </inputType>
         </tool>
         
      </toolChain>
   </extension>
</plugin>
```

### 📊 Real-time Debug Dashboard

#### Memory Viewer Dashboard
```html
<!-- debug_dashboard.html - Real-time Debug Interface -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TRS-80 FPGA Debug Dashboard</title>
    <style>
        body { 
            font-family: 'Monaco', 'Menlo', monospace; 
            background: #1e1e1e; 
            color: #d4d4d4; 
            margin: 0; 
        }
        .dashboard { 
            display: grid; 
            grid-template-columns: 1fr 1fr; 
            gap: 20px; 
            padding: 20px; 
        }
        .panel { 
            background: #252526; 
            border: 1px solid #3e3e42; 
            border-radius: 4px; 
            padding: 15px; 
        }
        .register-grid { 
            display: grid; 
            grid-template-columns: repeat(4, 1fr); 
            gap: 10px; 
        }
        .register { 
            background: #2d2d30; 
            padding: 8px; 
            border-radius: 3px; 
            text-align: center; 
        }
        .memory-view { 
            font-family: monospace; 
            font-size: 12px; 
            line-height: 1.4; 
        }
        .breakpoint { 
            background: #ff0000; 
            color: white; 
        }
        .current-pc { 
            background: #00ff00; 
            color: black; 
        }
        .status-bar { 
            background: #007acc; 
            color: white; 
            padding: 5px 15px; 
            position: fixed; 
            bottom: 0; 
            width: 100%; 
        }
    </style>
</head>
<body>
    <div class="dashboard">
        <!-- CPU Registers Panel -->
        <div class="panel">
            <h3>Z80 CPU Registers</h3>
            <div class="register-grid">
                <div class="register">A: <span id="reg-a">00</span></div>
                <div class="register">F: <span id="reg-f">00</span></div>
                <div class="register">B: <span id="reg-b">00</span></div>
                <div class="register">C: <span id="reg-c">00</span></div>
                <div class="register">D: <span id="reg-d">00</span></div>
                <div class="register">E: <span id="reg-e">00</span></div>
                <div class="register">H: <span id="reg-h">00</span></div>
                <div class="register">L: <span id="reg-l">00</span></div>
                <div class="register">SP: <span id="reg-sp">0000</span></div>
                <div class="register">PC: <span id="reg-pc">0000</span></div>
                <div class="register">IX: <span id="reg-ix">0000</span></div>
                <div class="register">IY: <span id="reg-iy">0000</span></div>
            </div>
        </div>
        
        <!-- Memory Viewer Panel -->
        <div class="panel">
            <h3>Memory Viewer</h3>
            <div class="memory-view" id="memory-display">
                <!-- Memory content will be populated by JavaScript -->
            </div>
        </div>
        
        <!-- Disassembly Panel -->
        <div class="panel">
            <h3>Disassembly</h3>
            <div class="memory-view" id="disassembly-display">
                <!-- Disassembly will be populated by JavaScript -->
            </div>
        </div>
        
        <!-- Stack Viewer Panel -->
        <div class="panel">
            <h3>Stack Viewer</h3>
            <div class="memory-view" id="stack-display">
                <!-- Stack content will be populated by JavaScript -->
            </div>
        </div>
    </div>
    
    <div class="status-bar">
        Status: <span id="debug-status">Connected</span> | 
        Target: <span id="target-info">TRS-80 FPGA</span> |
        Breakpoints: <span id="breakpoint-count">0</span>
    </div>

    <script>
        class TRS80DebugDashboard {
            constructor() {
                this.websocket = null;
                this.connected = false;
                this.registers = {};
                this.memory = new Array(65536).fill(0);
                this.pc = 0x0000;
                
                this.connect();
                this.updateDisplay();
            }
            
            connect() {
                this.websocket = new WebSocket('ws://localhost:8080/debug');
                
                this.websocket.onopen = () => {
                    this.connected = true;
                    document.getElementById('debug-status').textContent = 'Connected';
                    console.log('Connected to TRS-80 Debug Server');
                };
                
                this.websocket.onmessage = (event) => {
                    const data = JSON.parse(event.data);
                    this.handleDebugData(data);
                };
                
                this.websocket.onclose = () => {
                    this.connected = false;
                    document.getElementById('debug-status').textContent = 'Disconnected';
                    setTimeout(() => this.connect(), 5000); // Reconnect
                };
            }
            
            handleDebugData(data) {
                switch(data.type) {
                    case 'registers':
                        this.registers = data.data;
                        this.updateRegisters();
                        break;
                    case 'memory':
                        this.memory = data.data;
                        this.updateMemoryView();
                        break;
                    case 'pc_changed':
                        this.pc = data.pc;
                        this.updateDisassembly();
                        break;
                    case 'breakpoint_hit':
                        this.handleBreakpointHit(data);
                        break;
                }
            }
            
            updateRegisters() {
                document.getElementById('reg-a').textContent = 
                    this.registers.a?.toString(16).padStart(2, '0').toUpperCase() || '00';
                document.getElementById('reg-f').textContent = 
                    this.registers.f?.toString(16).padStart(2, '0').toUpperCase() || '00';
                document.getElementById('reg-b').textContent = 
                    this.registers.b?.toString(16).padStart(2, '0').toUpperCase() || '00';
                document.getElementById('reg-c').textContent = 
                    this.registers.c?.toString(16).padStart(2, '0').toUpperCase() || '00';
                document.getElementById('reg-d').textContent = 
                    this.registers.d?.toString(16).padStart(2, '0').toUpperCase() || '00';
                document.getElementById('reg-e').textContent = 
                    this.registers.e?.toString(16).padStart(2, '0').toUpperCase() || '00';
                document.getElementById('reg-h').textContent = 
                    this.registers.h?.toString(16).padStart(2, '0').toUpperCase() || '00';
                document.getElementById('reg-l').textContent = 
                    this.registers.l?.toString(16).padStart(2, '0').toUpperCase() || '00';
                document.getElementById('reg-sp').textContent = 
                    this.registers.sp?.toString(16).padStart(4, '0').toUpperCase() || '0000';
                document.getElementById('reg-pc').textContent = 
                    this.registers.pc?.toString(16).padStart(4, '0').toUpperCase() || '0000';
                document.getElementById('reg-ix').textContent = 
                    this.registers.ix?.toString(16).padStart(4, '0').toUpperCase() || '0000';
                document.getElementById('reg-iy').textContent = 
                    this.registers.iy?.toString(16).padStart(4, '0').toUpperCase() || '0000';
            }
            
            updateMemoryView() {
                const memoryDisplay = document.getElementById('memory-display');
                let html = '';
                
                // Show 16 lines of 16 bytes each around PC
                const startAddr = Math.max(0, (this.pc & 0xFFF0) - 0x80);
                
                for (let addr = startAddr; addr < startAddr + 0x100; addr += 16) {
                    html += `<div class="memory-line">`;
                    html += `<span class="address">${addr.toString(16).padStart(4, '0').toUpperCase()}:</span> `;
                    
                    for (let i = 0; i < 16; i++) {
                        const byteAddr = addr + i;
                        const byte = this.memory[byteAddr] || 0;
                        const classes = [];
                        
                        if (byteAddr === this.pc) classes.push('current-pc');
                        
                        html += `<span class="${classes.join(' ')}">${byte.toString(16).padStart(2, '0').toUpperCase()}</span> `;
                    }
                    
                    html += `</div>`;
                }
                
                memoryDisplay.innerHTML = html;
            }
            
            updateDisassembly() {
                // Simplified disassembly display
                const disassemblyDisplay = document.getElementById('disassembly-display');
                let html = '';
                
                for (let i = -5; i <= 5; i++) {
                    const addr = this.pc + i;
                    const opcode = this.memory[addr] || 0;
                    const instruction = this.disassembleOpcode(opcode);
                    const classes = addr === this.pc ? 'current-pc' : '';
                    
                    html += `<div class="${classes}">`;
                    html += `${addr.toString(16).padStart(4, '0').toUpperCase()}: ${instruction}`;
                    html += `</div>`;
                }
                
                disassemblyDisplay.innerHTML = html;
            }
            
            disassembleOpcode(opcode) {
                // Simplified Z80 disassembly
                const instructions = {
                    0x00: 'NOP',
                    0x01: 'LD BC, nn',
                    0x02: 'LD (BC), A',
                    0x03: 'INC BC',
                    0x04: 'INC B',
                    0x05: 'DEC B',
                    0x06: 'LD B, n',
                    0x07: 'RLCA',
                    0x08: 'EX AF, AF\'',
                    0x09: 'ADD HL, BC',
                    0x0A: 'LD A, (BC)',
                    0x0B: 'DEC BC',
                    0x0C: 'INC C',
                    0x0D: 'DEC C',
                    0x0E: 'LD C, n',
                    0x0F: 'RRCA',
                    // ... more instructions
                };
                
                return instructions[opcode] || `DB ${opcode.toString(16).padStart(2, '0')}H`;
            }
            
            updateDisplay() {
                if (this.connected) {
                    // Request updated data from server
                    this.websocket.send(JSON.stringify({command: 'get_registers'}));
                    this.websocket.send(JSON.stringify({command: 'get_memory', start: 0, length: 65536}));
                }
                
                setTimeout(() => this.updateDisplay(), 100); // Update every 100ms
            }
        }
        
        // Initialize dashboard when page loads
        document.addEventListener('DOMContentLoaded', () => {
            new TRS80DebugDashboard();
        });
    </script>
</body>
</html>
```

### 🚀 Automated Testing & CI/CD

#### Unit Testing Framework für Z80
```python
#!/usr/bin/env python3
# z80_unit_test.py - Unit Testing Framework für Z80 Assembly

import subprocess
import tempfile
import os
import json
from typing import List, Dict, Any

class Z80TestFramework:
    def __init__(self, assembler_path: str = "z80-unknown-elf-as"):
        self.assembler_path = assembler_path
        self.test_results = []
        
    def run_test_suite(self, test_file: str) -> Dict[str, Any]:
        """Run a complete test suite from JSON configuration"""
        with open(test_file, 'r') as f:
            test_config = json.load(f)
            
        results = {
            'suite_name': test_config['name'],
            'tests': [],
            'passed': 0,
            'failed': 0,
            'total': 0
        }
        
        for test in test_config['tests']:
            result = self.run_single_test(test)
            results['tests'].append(result)
            results['total'] += 1
            
            if result['passed']:
                results['passed'] += 1
            else:
                results['failed'] += 1
                
        return results
    
    def run_single_test(self, test_config: Dict[str, Any]) -> Dict[str, Any]:
        """Run a single test case"""
        test_name = test_config['name']
        assembly_code = test_config['code']
        expected_registers = test_config.get('expected_registers', {})
        expected_memory = test_config.get('expected_memory', {})
        
        print(f"Running test: {test_name}")
        
        try:
            # Create temporary assembly file
            with tempfile.NamedTemporaryFile(mode='w', suffix='.asm', delete=False) as temp_asm:
                temp_asm.write(assembly_code)
                temp_asm_path = temp_asm.name
            
            # Assemble and simulate
            simulation_result = self.simulate_z80_code(temp_asm_path)
            
            # Check results
            passed = True
            errors = []
            
            # Check register expectations
            for reg, expected_value in expected_registers.items():
                actual_value = simulation_result['registers'].get(reg.lower(), 0)
                if actual_value != expected_value:
                    passed = False
                    errors.append(f"Register {reg}: expected {expected_value:02X}, got {actual_value:02X}")
            
            # Check memory expectations
            for addr, expected_value in expected_memory.items():
                addr_int = int(addr, 16) if isinstance(addr, str) else addr
                actual_value = simulation_result['memory'].get(addr_int, 0)
                if actual_value != expected_value:
                    passed = False
                    errors.append(f"Memory {addr_int:04X}: expected {expected_value:02X}, got {actual_value:02X}")
            
            # Cleanup
            os.unlink(temp_asm_path)
            
            return {
                'name': test_name,
                'passed': passed,
                'errors': errors,
                'execution_time': simulation_result.get('execution_time', 0)
            }
            
        except Exception as e:
            return {
                'name': test_name,
                'passed': False,
                'errors': [f"Test execution failed: {str(e)}"],
                'execution_time': 0
            }
    
    def simulate_z80_code(self, asm_file: str) -> Dict[str, Any]:
        """Simulate Z80 assembly code execution"""
        # This would integrate with your FPGA simulation or software emulator
        # For now, return mock results
        return {
            'registers': {
                'a': 0x42,
                'b': 0x00,
                'c': 0x00,
                'pc': 0x0010
            },
            'memory': {
                0x4000: 0x42,
                0x4001: 0x00
            },
            'execution_time': 0.001
        }

# Example test configuration
TEST_CONFIG = {
    "name": "Z80 Basic Instructions Test Suite",
    "tests": [
        {
            "name": "LD A, immediate",
            "code": """
                ORG 0000H
                LD A, 42H
                HALT
            """,
            "expected_registers": {
                "A": 0x42
            }
        },
        {
            "name": "ADD A, B",
            "code": """
                ORG 0000H
                LD A, 10H
                LD B, 20H
                ADD A, B
                HALT
            """,
            "expected_registers": {
                "A": 0x30,
                "B": 0x20
            }
        },
        {
            "name": "Memory operations",
            "code": """
                ORG 0000H
                LD A, 55H
                LD (4000H), A
                LD B, (4000H)
                HALT
            """,
            "expected_registers": {
                "A": 0x55,
                "B": 0x55
            },
            "expected_memory": {
                "4000": 0x55
            }
        }
    ]
}

if __name__ == "__main__":
    # Save test configuration
    with open('z80_tests.json', 'w') as f:
        json.dump(TEST_CONFIG, f, indent=2)
    
    # Run tests
    framework = Z80TestFramework()
    results = framework.run_test_suite('z80_tests.json')
    
    # Print results
    print(f"\nTest Results for {results['suite_name']}:")
    print(f"Total: {results['total']}, Passed: {results['passed']}, Failed: {results['failed']}")
    print(f"Success Rate: {results['passed']/results['total']*100:.1f}%\n")
    
    for test in results['tests']:
        status = "PASS" if test['passed'] else "FAIL"
        print(f"[{status}] {test['name']}")
        if not test['passed']:
            for error in test['errors']:
                print(f"  Error: {error}")
```

#### GitHub Actions CI/CD Pipeline
```yaml
# .github/workflows/trs80_fpga_ci.yml
name: TRS-80 FPGA CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    container: 
      image: hdlc/ghdl:yosys
      
    steps:
    - uses: actions/checkout@v3
    
    - name: Install Z80 Toolchain
      run: |
        apt-get update
        apt-get install -y wget python3 python3-pip
        wget https://github.com/z88dk/z88dk/releases/latest/download/z88dk-linux.tgz
        tar -xzf z88dk-linux.tgz
        echo "$(pwd)/z88dk/bin" >> $GITHUB_PATH
    
    - name: Install Python Dependencies
      run: |
        pip3 install cocotb pytest pyverilog
    
    - name: Run Z80 Unit Tests
      run: |
        python3 tests/z80_unit_test.py
        
    - name: Lint Verilog Code
      run: |
        find . -name "*.v" -exec verilator --lint-only {} \;
        
    - name: Synthesize FPGA Design
      run: |
        cd fpga
        yosys -s synthesis.ys
        
    - name: Generate Documentation
      run: |
        doxygen Doxyfile
        
    - name: Upload Artifacts
      uses: actions/upload-artifact@v3
      with:
        name: build-artifacts
        path: |
          build/
          docs/html/
          
  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Download Artifacts
      uses: actions/download-artifact@v3
      with:
        name: build-artifacts
        
    - name: Deploy Documentation
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./docs/html
```

### ✅ IDE Integration Checkliste

**VS Code Setup:**
- [ ] Essential Extensions installiert
- [ ] Workspace Configuration konfiguriert
- [ ] Debug Launch Configuration funktional
- [ ] Build Tasks definiert
- [ ] Custom Z80 Extension aktiviert

**CLion Integration:**
- [ ] CMake Toolchain für Z80 konfiguriert
- [ ] Project Settings korrekt
- [ ] Remote Debugging funktional
- [ ] Code Navigation verfügbar
- [ ] Build Targets definiert

**Eclipse CDT:**
- [ ] Custom Toolchain definiert
- [ ] Project importiert
- [ ] Cross-Development Setup
- [ ] Plugin Configuration aktiv

**Debug Dashboard:**
- [ ] Real-time Register Display
- [ ] Memory Viewer funktional
- [ ] Disassembly Anzeige
- [ ] WebSocket Kommunikation
- [ ] Breakpoint Visualization

**CI/CD Pipeline:**
- [ ] Automated Testing läuft
- [ ] FPGA Synthesis getestet
- [ ] Documentation generiert
- [ ] Artifacts deployed
- [ ] Quality Gates passiert

---

**Zeit-Aufwand:** 1-2 Tage | **Schwierigkeit:** ⭐⭐⭐⭐☆

Damit haben Sie eine vollwertige, professionelle Entwicklungsumgebung für Z80 Assembly auf dem FPGA TRS-80!