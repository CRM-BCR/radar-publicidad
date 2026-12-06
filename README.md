# Radar y Generador de Publicidad

App web con acceso por usuario (Supabase). La IA no publica nada: entrega prompts de imágenes, guion, voz en off, pautas de CapCut, descripción y primer comentario.

- `index.html`: la aplicación (Crear, Consultor, Mi manual).
- `supabase/functions/radar-ia`: función que llama a la IA. Secreto en Supabase: `GEMINI_API_KEY`. Para cambiar a Claude: `ANTHROPIC_API_KEY` e `IA_PROVIDER=claude`.
- Consultor: los adjuntos (hasta 50 MB) van al bucket privado `radar-adjuntos`, cada usuario en su carpeta; se limpian solos.

No guardar aquí claves secretas ni manuales.
