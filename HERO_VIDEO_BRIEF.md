# Hero Video — Re-encuadre para markofilipic.design

## Formato final
- **Aspecto**: 16:9 horizontal (1920×1080 o 2560×1440)
- **Duración**: 6–10 segundos, loop suave
- **Sin vignette** — sacarlo del compositor

## El problema actual
- El video es cuadrado (2332×2332) y el hero es panorámico → se recorta mucho
- La primera cámara (vista lejana) se pierde al recortar arriba/abajo
- La segunda cámara (cercana) se ve bien pero queda cortada en los bordes
- El vignette de la composición se nota en los bordes

## Qué hacer
1. **Cambiar la resolución del render a 16:9** (1920×1080 o más)
2. **Re-encuadrar las cámaras** para que la acción principal (azulejos cayendo + mesa) quede centrada en el frame horizontal
3. **Ambas tomas deben funcionar en 16:9** — asegurar que tanto la vista lejana como la cercana muestren la acción completa dentro del frame
4. **Sacar el vignette del compositor** (nodo Glare o Lens Distortion si lo tiene)
5. **Mismo estilo de luz** — mantener la iluminación dramática que ya tiene

## Encuadre sugerido por toma
- **Toma 1 (lejana)**: Mesa centrada, se ve el piso y algo de pared arriba. Los azulejos caen desde arriba del frame
- **Toma 2 (cercana)**: Esquina de la mesa con azulejos, se ve la textura de la madera y los azulejos aterrizando

## Render
- Dejar tirando toda la noche
- Exportar como PNG sequence o directamente MP4
- Yo después lo comprimo para web (target: <5MB)
