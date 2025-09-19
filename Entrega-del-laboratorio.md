# 🧪 LABORATORIO COLABORATIVO EN GITHUB

**Autores:**
- Aimar Barranco Loukili como *Trabajador B*
- Pablo Olmo López como *Trabajador C*
- Juan David Olivera González como *Trabajador D*

📎 **Enlace al repositorio:**  
[https://github.com/pabloolmo02/lab_grupo1](https://github.com/pabloolmo02/lab_grupo1)

---

## 1. 🛠️ Preparación del repositorio

- Se creó un nuevo repositorio público llamado **`lab_grupo1`** bajo la cuenta de Pablo Olmo.
- Se configuraron las opciones iniciales del repositorio: descripción, visibilidad y README.
- Se añadió un archivo `.gitignore` y una licencia.

📷 *Captura realizada desde el usuario de Pablo Olmo (por eso no aparece como colaborador):*
![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/1.png)


---

## 2. 🗂️ Creación de Issues iniciales

Se crearon los primeros issues para distribuir el trabajo entre los miembros del equipo:

- `Issue #1`: Crear archivo `introduccion.txt` → asignado a B  
- `Issue #2`: Crear archivo `manual-usuario.txt` → asignado a C  
- `Issue #3`: Crear archivo `historia.txt` → asignado a D

Cada issue fue documentado con título, descripción y asignación correspondiente.
![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/2.png)

---

## 3. 🧱 Desarrollo inicial (B, C, D)

Cada miembro creó su rama siguiendo la convención `feature/...` y desarrolló su parte:

- **B** creó `feature/introduccion` y añadió `introduccion.txt`
- **C** creó `feature/manual` y añadió `manual-usuario.txt`
- **D** creó `feature/historia` y añadió `historia.txt`

Los commits incluyeron descripciones detalladas del contenido añadido.
![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/3.png)

---

## 4. 🔍 Revisión de PRs y rechazo simulado

Se subieron las ramas y se crearon Pull Requests (PR) hacia `main`.

Durante la revisión:

- Se aceptaron algunos PRs tras revisión.
- Se rechazó (simuladamente) uno de los PRs para representar un proceso real de revisión y mejora.
- El miembro correspondiente hizo los cambios solicitados y volvió a subir el PR corregido.

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/4.png)

---

## 5. 📝 Nuevas Issues (A)

Se asignó a **A** una nueva mejora a través del siguiente issue:

- `Issue #6 (Enhancement)`: Actualizar `manual-usuario.txt` → asignado a D

Se creó la rama `enhancement/manual-usuario`, se realizaron mejoras al archivo y se subió un nuevo PR hacia `main`.

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/5.png)

---

## 6. ⚔️ Conflicto intencionado

Para practicar la resolución de conflictos:

- Se generó un conflicto en el archivo `manual-usuario.txt` entre dos ramas distintas.
- El conflicto fue resuelto manualmente en la rama local.
- Posteriormente, se hizo el merge de forma limpia hacia `main`.

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/1.png)
![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/1.png)

---

## 7. 🔄 Revisiones cruzadas

Cada miembro del grupo revisó el trabajo de otro:

- Se asignaron PRs entre compañeros para revisión cruzada.
- Se añadieron comentarios y sugerencias en GitHub.
- Los autores realizaron ajustes en base al feedback recibido.

---

## 8. 🏷️ Tag y Release

- Se creó un tag (`v1.0.0`) desde la rama `main`.
- Se generó un **Release** desde GitHub incluyendo:
  - Archivos agregados
  - Cambios realizados
  - Notas de la versión

Esto permitió una distribución clara de la primera versión del proyecto.

---

## 9. 🚀 Avanzado PRO – GitHub Actions

Se configuró una **GitHub Action** para automatizar el flujo del proyecto:

- Se añadió un workflow en `.github/workflows/` para ejecutar pruebas (o simplemente validar pushes).
- Se ejecutó automáticamente en cada push y pull request a `main`.
- Se verificó que el CI (Integración Continua) funcionara correctamente.

---

### ✅ Fin del laboratorio

