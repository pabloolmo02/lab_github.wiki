# ENTREGA DEL LABORATORIO

**Autores:**
- Aimar Barranco Loukili como *Trabajador B*
- Pablo Olmo López como *Trabajador C*
- Juan David Olivera González como *Trabajador D*

**Enlace al repositorio:**  
[https://github.com/pabloolmo02/lab_grupo1](https://github.com/pabloolmo02/lab_grupo1)

---

## 1. Preparación del repositorio

- Se creó un nuevo repositorio público llamado **`lab_grupo1`** bajo la cuenta de Pablo Olmo.
- Se configuraron las opciones iniciales del repositorio: descripción, visibilidad y README.
- Se añadió un archivo `.gitignore` y una licencia.

 *Captura realizada desde el usuario de Pablo Olmo (por eso no aparece como colaborador):*
![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/1.png)


---

## 2. Creación de Issues iniciales

Se crearon los primeros issues para distribuir el trabajo entre los miembros del equipo:

- `Issue #1`: Crear archivo `introduccion.txt` → asignado a B  
- `Issue #2`: Crear archivo `manual-usuario.txt` → asignado a C  
- `Issue #3`: Crear archivo `historia.txt` → asignado a D

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/2.png)

---

## 3. Desarrollo inicial (B, C, D)

Cada miembro creó su rama siguiendo la convención `feature/...` y desarrolló su parte:

- **B** creó `feature/introduccion` y añadió `introduccion.txt`
- **C** creó `feature/manual` y añadió `manual-usuario.txt`
- **D** creó `feature/historia` y añadió `historia.txt`

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/3.png)

---

## 4. Revisión de PRs y rechazo simulado

Se subieron las ramas y se crearon Pull Requests (PR) hacia `main`.

- Se aceptaron algunos PRs tras revisión.
- Se rechazó (simuladamente) uno de los PRs para representar un proceso real de revisión y mejora.
- El miembro correspondiente hizo los cambios solicitados y volvió a subir el PR corregido.

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/4.png)

---

## 5. Nuevas Issues (A)

Se asignó a **A** una nueva mejora a través del siguiente issue:

- `Issue #6 (Enhancement)`: Actualizar `manual-usuario.txt` → asignado a D

Se creó la rama `enhancement/manual-usuario`, se realizaron mejoras al archivo y se subió un nuevo PR hacia `main`.

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/5.png)

---

## 6. Conflicto intencionado

Para practicar la resolución de conflictos:

- Se generó un conflicto en el archivo `manual-usuario.txt` entre dos ramas distintas.
- El conflicto fue resuelto manualmente en la rama local.
- Posteriormente, se hizo el merge de forma limpia hacia `main`.

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/6.png)
![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/7.png)
![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/8.png)
![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/9.png)

---

## 7. Revisiones cruzadas

Cada miembro del grupo revisó el trabajo de otro:

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/10.png)

---

## 8. Tag y Release

- Se creó un tag (`v1.0.0`) desde la rama `main`.
- Se generó un **Release** desde GitHub

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/11.png)

---

## 9. (Opcional) Contribución externa

- Otro grupo o un fork añade agradecimientos.txt .
- Abre PR desde su fork.

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/12.png)

---

## 10. Avanzado PRO – GitHub Actions
# CI: validar `.txt` no vacíos

* **Archivo**: `.github/workflows/ci.yml`
* **Cuándo corre**: en cada **pull\_request** y en **push** a `main`.
* **Qué hace**:
  1. Hace *checkout* del repo.
  2. Determina qué `.txt` revisar:
     * En **PR**: solo los `.txt` modificados.

![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/13.png)
![alt](https://github.com/pabloolmo02/lab_grupo1/blob/main/ImgWiki/14.png)

---

### Fin del laboratorio


