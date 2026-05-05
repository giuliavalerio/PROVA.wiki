
## `Bathymetry.md`

```markdown
# Bathymetry

The `bathymetry.dat` file defines the geometry and grid of the model domain which must be placed within the "pre" folder.

## Key concepts

- AEM3D uses a 3D Cartesian grid.
- Cells may be classified as:
  - `land`
  - `interior`
  - `open`
- Vertical coordinates use positive `z` upward.

## Important parameters to be definted in the file

- `x_rows`
- `y_columns`
- `z_layers`
- `land_value`
- `open_value`
- `x_grid`
- `y_grid`
- `dx`
- `dy`
- `dz`

## Vertical grid

The vertical grid is defined by specifying the thickness of each layer in a column vector like: 
0.1	dz
0.1	dz
0.1	dz
0.1	dz
...

## Horizontal grid

The horizontal grid is defined by specifying the depth of each cell in a matrix format

