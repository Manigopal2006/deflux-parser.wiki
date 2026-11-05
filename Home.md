Welcome to the deflux-parser wiki!

SYSTEM SPECIFICATION: Stochastic & Algorithmic Code Analyzer (SACA)
TARGET PLATFORM: .NET 8.0 / .NET 9.0 (Cross-Platform: macOS osx-arm64/osx-x64, Linux linux-x64, Windows win-x64)
ENGINE TYPE: Deterministic Compiler-Driven Static & Statistical Analyzer (0% AI / 0% LLM Dependencies)

================================================================================
1. CORE PURPOSE & OBJECTIVES
================================================================================
Build a high-performance C# application that takes raw C# source code as input and deterministically outputs:
1. Control Flow Graph (CFG) visual representation in Mermaid.js syntax.
2. Markov Chain transition probability matrices and Shannon Entropy scoring across Basic Blocks.
3. Brute-force complexity detection via combined AST depth analysis and Monte Carlo empirical Non-Linear Least Squares (NLS) regression.
4. Programmatic, deterministic data-structure refactoring recommendations (e.g., O(N) List.Contains inside loops -> O(1) HashSet<T> / Dictionary<K,V>).

================================================================================
2. PARSING & SEMANTIC ANALYSIS ENGINE
================================================================================
- Use Roslyn Compiler SDK: `Microsoft.CodeAnalysis.CSharp` & `Microsoft.CodeAnalysis.FlowAnalysis`.
- Cross-Platform Assembly Resolution: Dynamically resolve core assembly references via `AppContext.BaseDirectory` and `typeof(object).Assembly.Location` to support macOS (ARM64/Intel), Linux, and Windows without hardcoded paths.
- AST Traversal: Extend `CSharpSyntaxWalker` to track:
  - Loop nesting depth (`ForStatementSyntax`, `ForEachStatementSyntax`, `WhileStatementSyntax`, `DoStatementSyntax`).
  - Invocations inside loops (specifically detecting unindexed linear searches like `List<T>.Contains`, `Array.Exists`, or `List<T>.Find`).

================================================================================
3. CONTROL FLOW GRAPH (CFG) & MARKOV CHAIN ENGINE
================================================================================
- Basic Block Analysis: Extract `ControlFlowGraph` using `Microsoft.CodeAnalysis.FlowAnalysis.ControlFlowGraph.Create()`.
- Mermaid.js Export: Convert Basic Blocks (`Ordinal`, `ConditionalSuccessor`, `FallThroughSuccessor`) into a standard `graph TD` flowchart.
- Stochastic Model (Markov Transition Matrix):
  - Model CFG as a Directed Graph with state transition matrix P of size [N x N] where N is the number of Basic Blocks.
  - Basic Block with Conditional + Fallthrough -> Set P[i, conditional] = 0.5, P[i, fallthrough] = 0.5.
  - Basic Block with Fallthrough only -> Set P[i, fallthrough] = 1.0.
- Shannon Entropy Calculation:
  Compute Control Flow Variance Entropy H(X):
  H(X) = - \sum_{i} \sum_{j} P_{i,j} \log_2(P_{i,j})  (for P_{i,j} > 0)
  Threshold Alert: If H(X) > 3.0 bits, trigger a "High Cyclomatic/Path Complexity" alert.

================================================================================
4. MONTE CARLO SAMPLING & STATISTICAL CURVE FITTING
================================================================================
- Workload Sampling: Execute synthetic workload simulations across scalable input dimensions:
  N \in {100, 500, 1000, 2000, 4000}.
- Execution Measurement: Use high-precision `System.Diagnostics.Stopwatch` averaged over M = 20 Monte Carlo runs per N.
- Non-Linear Least Squares (NLS) Regression:
  Fit empirical runtime T(N) against candidate growth models:
  - Linear Model: f_1(N) = N
  - Quadratic Model: f_2(N) = N^2
  - Exponential Model: f_3(N) = 2^N
- Goodness-of-Fit Coefficient of Determination (R^2):
  Calculate R^2 for each candidate model f_k(N):
  c_k = \frac{\sum T(N_i) \cdot f_k(N_i)}{\sum (f_k(N_i))^2}
  R^2 = 1 - \frac{\sum (T(N_i) - c_k \cdot f_k(N_i))^2}{\sum (T(N_i) - \bar{T})^2}
- Decision Rule:
  If R^2(N^2) > 0.95 AND R^2(N^2) > R^2(N), classify code as Quadratic Brute Force O(N^2) and recommend O(1) Hash-based structures.

================================================================================
5. CROSS-PLATFORM DEPLOYMENT & CLI FORMAT
================================================================================
- Target Frameworks: net8.0 or net9.0.
- Publish Targets:
  - macOS Apple Silicon: `dotnet publish -c Release -r osx-arm64 --self-contained -p:PublishSingleFile=true`
  - macOS Intel: `dotnet publish -c Release -r osx-x64 --self-contained -p:PublishSingleFile=true`
  - Linux x64: `dotnet publish -c Release -r linux-x64 --self-contained -p:PublishSingleFile=true`
  - Windows x64: `dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true`
