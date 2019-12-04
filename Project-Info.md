## Description
This Python project solves the 2D Laplace equation with dirichlet boundary conditions.  
Import of numpy and matplotlib.pyplot required

## Solver information
- Finite volume formulation
- 2nd order accurate centered interpolation of interior nodes
- 1st order accurate interpolation of bounding nodes
- Solved via Gauss-Seidel iteration

### Input
- Fluent Mesh File (ascii)
- User settings

### Output
- 2D mesh plot
- Convergence plot
- Solution contour plot
- Solution 3D plots (cell centroids and vertices)
- Residuals 3D plot (cell centroids)

## Figures
### Mesh 1
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/mesh1.png)
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/contour1.png)
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/residuals1.png)
### Mesh 2
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/mesh2.png)
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/convergence2.png)
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/vertices2.png)
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/contour2.png)
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/residuals2.png)
### Mesh 3
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/mesh3.png)
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/contour3.png)
![](https://github.com/rileysimpson/2D_Finite_Volume/blob/master/images/convergence3.png)