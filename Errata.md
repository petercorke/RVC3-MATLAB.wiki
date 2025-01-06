This page contains error and clarifications for the book. To create errata please post an Issue on Github and use the errata template.

### Chapter 6, page 233, (6.22) [Issue #15](https://github.com/petercorke/RVC3-python/issues/15)

This is the insertion Jacobian for the SLAM case, not the landmark-only case as it should be.  For the landmark-only case the Jacobian is
```math
{\bf Y}_z = \frac{\partial {\bf y}}{\partial {\bf z}} = \left( \begin{array}{c|c}
{\bf 1}_{M \times M} & {\bf 0}_{M \times 2} \\
{\bf 0}_{2 \times M} & {\bf G}_z
\end{array} \right)
```

For the SLAM case (6.22) applies using the definition of $`{\bf G}_x`$ from (6.27).

### Appendix C1.4.1, page 723

There's an error in the third code snippet on the page
```
x = inv(sqrtm(E))*y;
plot(x(:,1),x(:,2));
```
should be
```
x = inv(sqrtm(E))*y;
clf; plot(x(1,:),x(2,:));
```
because the arrays `x` and `y` are both 2x50, ie. each column is a point.