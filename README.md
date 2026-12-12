# PhysVerify-Agent
**Autonomous Symbolic & Numerical Verification Harness for Physical-Engineering's Last Exam**

## Architecture
1. **Parameter & Unit Extraction**: Parses SI/Imperial units and physical constraints.
2. **Dimensional Guard**: Validates unit consistency prior to numerical execution.
3. **Deterministic Solver (`SymPy` / `SciPy` / `NumPy`)**: Offloads algebraic, structural, thermal, and circuit equations.
4. **Boundary & Physics Critic**: Audits energy conservation and order-of-magnitude bounds.