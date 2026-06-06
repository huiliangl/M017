# 012Z SPI panel port notes

This repository snapshot does not contain the full ArtInChip SDK tree. The
driver file added under `bsp/artinchip/drv/display/panel/panel_dbi_st7789.c`
is intended to be copied over the SDK file with the same path.

## Panel selection

The ST7789 driver now contains four match entries:

| Match id | Name | Interface | Resolution |
| --- | --- | --- | --- |
| 0 | p3 | I8080 RGB565 8-bit | 240x320 |
| 1 | t3 | SPI 4-line RGB565 | 240x320 |
| 2 | v3 | SPI 4-line RGB565 | 240x320 |
| 3 | 012z | SPI 4-line RGB565 | 240x240 |

For the 012Z screen, set:

```c
#define ST7789_MATCH_ID 3
```

or add the following Kconfig choice in the SDK's
`bsp/artinchip/drv/display/panel/Kconfig`:

```kconfig
choice
	prompt "ST7789 Match Table"
	depends on AIC_PANEL_DBI_ST7789
	default ST7789_012Z

	config ST7789_P3
		bool "P3 I8080 240x320"
	config ST7789_T3
		bool "T3 SPI 4LINE 240x320"
	config ST7789_V3
		bool "V3 SPI 4LINE 240x320"
	config ST7789_012Z
		bool "012Z SPI 4LINE 240x240"
endchoice

config ST7789_MATCH_ID
	int
	default 0 if ST7789_P3
	default 1 if ST7789_T3
	default 2 if ST7789_V3
	default 3 if ST7789_012Z
```

Keep `AIC_PANEL_DBI_ST7789` selected so the existing
`panel_dbi_st7789.c` build rule is used.

## Bring-up scope

- The 012Z entry uses SPI Type-C, `SPI_4LINE_RGB565`, for the first bring-up.
- The init table is mapped from the 012Z/Waveshare 1.3-inch ST7789 SPI example.
- The sequence ends with `RAMWR` (`0x2C`) so display BIST data can be streamed
  immediately after panel enable.
- SPI1 pinmux and board wiring are assumed to be defined by the target project.

After BIST is stable, the next step is to validate normal image output and then
move the panel entry to a QSPI format if the board wiring and DBI controller
configuration are ready.
