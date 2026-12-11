# Colors

Colors are plain numbers in the form 0xRRGGBB. The color blocks fit into every color slot of the strip and matrix blocks.

## Named color

```sig
informatiktheater.namedColor(informatiktheater.NamedColor.Red)
```

Gets one of the well-known colors: red, orange, yellow, green, blue, indigo, violet, pink, white and black (which switches the LED off).

## Red green blue

```sig
informatiktheater.rgb(255, 128, 0)
```

Mixes a color from red, green and blue. Each part goes from 0 to 255.

## Hue

```sig
informatiktheater.hueColor(85)
```

Gets a fully saturated color from the color wheel. The hue goes from 0 to 255.

## Color picker

A block with a field to pick a color. It is used in the rows of pixel pictures for the matrix.

## Pixel picture rows

```sig
informatiktheater.colorForLed16(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)
```

A row of 16 colors (or 32 colors for `colorForLed32`) to build a pixel picture. See [matrix](/docs/matrix).

## See also

[strip](/docs/strip), [matrix](/docs/matrix)
