**CUDA thread hierarchy is the fundamental to writing efficient .cu programs.**

CUDA Execution Hierarchy (Thread Organization):
Grid
└── Block (1D / 2D / 3D)
    └── Thread (1D / 2D / 3D)

Grid
└── Block 0
│   ├── Thread 0
│   ├── Thread 1
│   └── ...
└── Block 1
    ├── Thread 0
    └── ...