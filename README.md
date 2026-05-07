# Interior Space

Static Angular project for `interior.itkamianets.com`.

The project shows interior design categories for HoReCa businesses: cafes, restaurants, hotels, bars, lounges and other commercial spaces.

## Main idea

Landing page should show all interior categories as short sections.
Each category should have its own page generated from:

`src/data/categories.json`

## Pages

### Landing page

Route:

`/`

Show short sections for every category:

- category name
- short description
- preview image
- button/link: `View style`

### Category page

Route example:

`/category/loft`

Open full category content from:

`src/data/categories.json`

Each category page should show:

- title
- short description
- long description
- image gallery
- best for
- key materials
- color palette
- atmosphere
- HoReCa usage examples

## Categories

### Loft

Brick, metal, dark colors and industrial atmosphere for open spaces.

### Classic

Elegant wood, symmetry, warm lighting and premium comfortable interiors.

### Retro

Vintage furniture, bright accents and nostalgic atmosphere from past decades.

### Minimalism

Simple forms, clean space, light colors and minimal decoration.

### Scandinavian

Light wood, natural materials, warm textures and cozy simplicity.

### Industrial

Concrete, pipes, metal structures and factory-style dark commercial interiors.

### Modern

Clean shapes, accent lighting, glass and functional stylish business spaces.

### Luxury

Marble, gold, premium materials, chandeliers and expensive visual atmosphere.

### Boho

Plants, textiles, ethnic details, warm colors and creative relaxed mood.

### Eco

Natural materials, greenery, wood and sustainable cozy interior feeling.

### Japanese

Calm minimalism, wood, low furniture and balanced peaceful space.

### Mediterranean

Light walls, blue accents, stone and relaxed coastal atmosphere.

### Cyberpunk

Neon, dark colors, LED lighting and futuristic tech-inspired interiors.

### Steampunk

Brass, leather, mechanisms, decorative pipes and vintage-industrial atmosphere.

### French Cafe

Small tables, warm light and romantic European cafe mood.

### American Diner

Red sofas, neon lights and classic American 1950s cafe style.

### Art Deco

Geometry, gold, dark colors, symmetry and premium elegant atmosphere.

### Farmhouse

Wood, rustic comfort, warm lighting and simple home-like design.

### Tropical

Green plants, rattan, light colors and vacation-style relaxed atmosphere.

### Dark Elegance

Dark interiors, soft light and premium intimate restaurant atmosphere.

## Data structure

Recommended category object:

```json
{
	"slug": "loft",
	"name": "Loft",
	"shortDescription": "Brick, metal, dark colors and industrial atmosphere for open spaces.",
	"description": "Full description for category page.",
	"bestFor": ["Coffee shops", "Bars", "Burger restaurants"],
	"materials": ["Brick", "Metal", "Concrete", "Wood"],
	"colors": ["Black", "Gray", "Brown"],
	"atmosphere": "Urban, bold, industrial",
	"images": []
}
```
