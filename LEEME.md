# Álgebra · Edición docente 9 lista para GitHub

## Subir de una sola vez

1. Extrae este ZIP en una carpeta nueva.
2. Abre tu repositorio de GitHub, donde está index.html.
3. Pulsa Add file → Upload files.
4. Arrastra juntos los archivos de ESTA carpeta: index.html, documentos.js, pdfs_individuales.js, pdfs_secciones.js, Fuentes_VSCode.zip y LEEME.md. Incluye .nojekyll si aparece.
5. Pulsa Commit changes y confirma. Los archivos deben quedar en la raíz del repositorio, no dentro de otra carpeta.
6. Espera la actualización de Pages y recarga la web con Ctrl+F5.

La cabecera debe decir «Edición docente 9 · Lista para GitHub».

No necesitas crear ni subir carpetas de PDFs, datos o MATLAB. Tampoco debes subir este ZIP sin extraer. Si ya subiste carpetas de versiones anteriores, pueden permanecer: esta edición no depende de ellas.

## Todo lo que se conserva

- Las secciones 1.1, 1.2 y 1.3: 136 ejercicios y 2804 pasos explicados.
- Las demostraciones, las fórmulas y los ejemplos completos.
- Los laboratorios, sus controles, reinicio y avance por todos los casos.
- Gráficos 2D y 3D, construcción por puntos, zoom, rotación y exportación PNG.
- Temas de color, búsqueda, lectura completa y lectura paso a paso.
- PDF general, los 136 PDFs individuales y los tres PDFs por sección.
- Guía ilustrada, descargas de MATLAB y fuente LaTeX.
- Código fuente editable y pruebas.

## Abrir sin Internet

Mantén juntos los seis archivos visibles. Abre index.html en Chrome o Edge. Los ejercicios y gráficos están integrados en index.html. Al pulsar una descarga, se carga el archivo correspondiente de documentos desde esa misma carpeta. No se utiliza un servidor externo ni se rasterizan los PDFs.

## PDFs individuales y por sección

Los archivos documentos.js, pdfs_individuales.js y pdfs_secciones.js contienen los documentos originales. Al pedir una descarga, la página recupera el archivo exacto, conservando todas sus páginas, fórmulas vectoriales, fuentes y gráficos. No reconstruye ni modifica los PDFs. La primera descarga de cada grupo puede tardar unos segundos; las siguientes aprovechan la carga realizada.

## Editar en VS Code

Abre esta carpeta con Archivo → Abrir carpeta para consultar la web. Para editar los generadores Python y los datos, extrae Fuentes_VSCode.zip y sigue EMPIEZA_AQUI.md dentro de la carpeta de fuentes. El archivo de fuentes es material de edición, no necesitas extraerlo ni subir sus carpetas para publicar la web.

## Pruebas

La distribución se ha probado abriendo solo sus archivos finales y desde una subcarpeta HTTP. Se verifican los 136 ejercicios, los recorridos de laboratorio y las descargas reales de PDF general, individuales, por sección, guía, MATLAB y LaTeX.
