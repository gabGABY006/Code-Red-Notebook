# Code Red Syndicate — Team Notebook (Java)

Manual de referencia del equipo **Code Red Syndicate** para competencias de programación (ICPC y similares). Reúne plantillas, estructuras de datos y algoritmos en **Java**, cada uno con su complejidad, su implementación y un ejemplo de uso.

## Archivos

| Archivo | Descripción |
|---|---|
| `CodeRedSyndicate.tex` | Código fuente en LaTeX del notebook (aquí se edita) |
| `CodeRedSyndicate.pdf` | Versión compilada lista para imprimir (50 páginas, carta, dos columnas) |

## Contenido

1. **Plantillas Base y Optimización I/O**: template `Main`, `FastReader`, lector ultra rápido y errores típicos de Java en concurso
2. **Casteos y Conversiones**: bases numéricas, `String` ↔ números, `BigInteger`, colecciones
3. **Fechas y Tiempos (java.time)**: `LocalDate`, `LocalTime`, `LocalDateTime`, `Period`, `Duration`, `ChronoUnit`, formateo, ajustadores, zonas horarias, problemas típicos y fórmulas de calendario manuales
4. **Estructuras de Datos y Búsqueda**: Fenwick Tree, Segment Tree (iterativo y lazy), Merge Sort Tree, Sparse Table, DSU (clásico y con rollback), Trie
5. **Lower Bound y Upper Bound**: implementaciones propias, `TreeSet`/`TreeMap` y búsqueda binaria sobre la respuesta
6. **Algoritmos de Grafos**: BFS, DFS, Dijkstra, Bellman-Ford, Floyd-Warshall, Kruskal, Prim, Tarjan, puentes, LCA, 2-SAT, Edmonds-Karp y grids
7. **Cadenas**: KMP, Z-Function, hashing, Manacher, Boyer-Moore
8. **Programación Dinámica**: memoización, mochila, LCS, LIS, bitmask DP (TSP) y DP en árboles
9. **Manipulación de Bits**: popcount, submáscaras, SOS DP, trucos con XOR, `BitSet`
10. **Matemáticas Teóricas**: GCD, Euclides extendido, cribas, exponenciación modular, nCr, Miller-Rabin, CRT, Möbius
11. **Geometría Computacional**: primitivas, convex hull, polígonos, intersecciones, círculos, closest pair, rotating calipers y splines
12. **Fórmulas Matemáticas Esenciales**: sumas, combinatoria, geometría, probabilidad y exponenciación de matrices
13. **Casos de Estudio**: problemas resueltos completos

## Compilar el PDF

Requiere una distribución de LaTeX (TeX Live, MiKTeX) o [Overleaf](https://www.overleaf.com).

```bash
pdflatex CodeRedSyndicate.tex
pdflatex CodeRedSyndicate.tex   # segunda pasada para el índice
```

En Overleaf basta con subir el `.tex` y compilar con **pdfLaTeX**.

## Uso en concurso

- La clase pública debe llamarse `Main` y no llevar `package`.
- Copiar la plantilla del Capítulo 1 y pegar los bloques que se necesiten como métodos o clases `static` dentro de `Main`.
- Terminar siempre con `out.flush()`.
- Para recursión profunda (DFS en grafos grandes) usar el truco del `Thread` con pila grande del Capítulo 1.

## Agregar contenido

Cada sección sigue la misma estructura:

```latex
\section{Nombre del Algoritmo}
\textbf{Complejidad de Tiempo:} $\mathcal{O}(...)$ \\
Descripción breve.
\begin{lstlisting}
// implementación
\end{lstlisting}
\subsubsection*{Ejemplo de uso}
\begin{lstlisting}
// ejemplo corto con su salida esperada en comentario
\end{lstlisting}
```

Antes de subir un cambio, verificar que el código compile con `javac` y volver a generar el PDF.

## Equipo

**Code Red Syndicate**
