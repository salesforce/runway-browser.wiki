# Idea: Compiling

Interpreting Runway models in JavaScript is slow, and that harms the simulator and model checker. We should be able to do better by compiling down to JavaScript/asm.js/WebASM. Eventually, especially for model checking, we'll want to compile down to a specialized model checker and/or C/Rust/Go.
