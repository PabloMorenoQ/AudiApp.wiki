El presente Sprint pretende establecer las bases del proyecto AudiApp realizado como una extensión de un producto ya existente que busca adicionar funcionalidades adicionales para dejar un producto mejor estructurado a Training Corporation S.A.S.

## Definición del producto (documento que se adjunta)
[S0-Definición del producto.pdf](https://github.com/user-attachments/files/18817754/S0-Definicion.del.producto.pdf)

## Documento base de arquitectura (documento que se adjunta)
[S0-Documento base arquitectura.pdf](https://github.com/user-attachments/files/18816863/S0-Documento.base.arquitectura.pdf)

## Evidencias de las ceremonias hechas durante el sprint (Wiki)
![WhatsApp Image 2025-02-10 at 6 11 18 PM](https://github.com/user-attachments/assets/ffbe0cd5-a563-48ec-9872-5b1b95a7018d)
![WhatsApp Image 2025-02-10 at 6 12 46 PM](https://github.com/user-attachments/assets/04f7b04a-0d62-4d38-a25e-0c2b67bc1e2a)
![WhatsApp Image 2025-02-12 at 1 30 52 PM](https://github.com/user-attachments/assets/6b4e5ce5-7763-4339-8052-5a73508c34ef)
![WhatsApp Image 2025-02-12 at 1 31 25 PM](https://github.com/user-attachments/assets/959e8e02-7c80-45ed-b447-c12b7844bf4b)

## Repositorios creados (link)
El repositorio donde estará alojado el código fuente del proyecto estará en un repositorio privado.

https://github.com/PabloMorenoEAFIT/AudiAppSource

Por favor pedir acceso al Scrum Master
![image](https://github.com/user-attachments/assets/39e87905-5644-4791-b624-3ceb9d126212)

## Reglas de programación

This section outlines the coding standards, project structure, and best practices for the current project. Follow these rules to ensure clean, maintainable, and scalable code.

### 1. Project Structure

Organize your Django project in a modular and clear structure. Example:

```
mi_proyecto/
├── config/
│ ├── settings/
│ │ ├── base.py
│ │ ├── local.py
│ │ ├── production.py
│ ├── urls.py
│ ├── wsgi.py
├── apps/
│ ├── core/
│ ├── usuarios/
│ ├── blog/
├── static/
├── templates/
├── manage.py
├── requirements/
│ ├── base.txt
│ ├── local.txt
│ ├── production.txt
```

- **`config/`**: Contains project configuration, split by environment (base, local, production).
- **`apps/`**: Each project functionality should be in a separate app (e.g., `usuarios`, `blog`).
- **`requirements/`**: Split dependencies by environment.


### 2. Naming Conventions

- **Classes**: Use `PascalCase`.
  
  ```python
  class UserProfile(models.Model):
      pass
- **Functions and Methods**: Use `snake_case`.
    ```python
    def get_user_profile(user_id):
    pass
    ```
- **Variables**: Use `snake_case`.
    ```python
    user_profile = UserProfile.objects.get(id=1)
     ```
- **Constants**: Use `UPPER_CASE`.
    ```python
    MAX_USERS = 100
     ```

### 3. Documentation and comments
- **Docstrings**: Use docstrings to document modules, classes, and functions.
 
     ```python
    def calculate_tax(amount):
    """
    Calculate tax for a given amount.

    :param amount: The base amount for calculation.
    :return: The calculated tax.
    """
    return amount * 0.16
     ```
- **Comments**: Use comments to explain the "why," not the "what." Avoid obvious comments.
   ```python
  # Check if the user has permissions (prevent unauthorized access)
  if user.has_perm('blog.edit_post'):
    ...
     ```
### 4. Code Formatting
-  **Indentation**: Use 4 spaces (no tabs).
- **Line Length**: Limit lines to 79 characters (PEP 8).
- **Imports**: Organize imports into sections and use absolute imports.

   ```python
   # Standard library
  import os
  from datetime import datetime

  # Third-party
  from django.db import models
  fr om rest_framework import serializers

  # Local
  from apps.usuarios.models import UserProfile
   ```

### 5. Django Best Practices
   ### Models
- Use `snake_case` for field names
- Define `__str__` for readable representation

   ```python
  class Post(models.Model):
    title = models.CharField(max_length=255)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
   ```
   ### Views
- Use Class-Based Views (CBVs) when possible.
- Keep business logic out of views.

   ```python
      from django.views.generic import ListView
  from .models import Post

  class PostListView(ListView):
    model = Post
    template_name = 'blog/post_list.html'
   ```

### Templates
- Use descriptive names for template files
- Avoid complex logic in templates; use custom template tags or filters if needed

### 6. Testing
- Write unit and integration test for every functionality
- Use `pytest` or Python's `unittest` module
- Name test files with the `test_` prefix

     ```python
      # tests/test_models.py
  from django.test import TestCase
  from apps.blog.models import Post

  class PostModelTest(TestCase):
    def test_create_post(self):
        post = Post.objects.create(title="Test Post", content="Test Content")
        self.assertEqual(post.title, "Test Post")
   ```
### 7. Security
- Never store passwords in plain text; use `make_password` and `check_password`.
- Protect sensitive views with `@login_required` or `@permission_required`
- Use `django-environ` to manage sensitive environment variables

### 8. Maintainability
- DRY Principle (Don't Repeat Yourself): Reuse code with mixins, helper functions, or custom template tags.
- KISS Principle (Keep It Simple, Stupid): Avoid over-engineering.
- YAGNI Principle (You Aren't Gonna Need It): Don't implement unnecessary features.

### 9. Commit Style
- Use clear and descriptive commit messages.
- Follow the Conventional Commits standard:
```bash
feat: Add user registration functionality
fix: Fix tax calculation bug
docs: Update project documentation
  ```
### 10. Additional Tools
- **Formatting**: Use `black` for automatic code formatting
- **Linting**: Use `flake8` or `pylint` to keep the code clean
- **Pre-commit**: Set up pre-commit hooks to run `black`, `flake8`, and tests before each commit.

## Interfaces de la aplicación a construir.
![WhatsApp Image 2025-02-16 at 9 53 05 PM](https://github.com/user-attachments/assets/e0268439-39fe-41cf-bdb0-7c781a796b1a)
![WhatsApp Image 2025-02-16 at 9 53 36 PM](https://github.com/user-attachments/assets/4746bf3a-9478-4778-91a7-dee2e86e7fa0)
![WhatsApp Image 2025-02-16 at 9 53 49 PM](https://github.com/user-attachments/assets/14a5814c-9370-4642-a196-4a05c0bf9e10)
![WhatsApp Image 2025-02-16 at 9 54 03 PM](https://github.com/user-attachments/assets/87f2c711-6757-4212-83f5-9d9008de2a77)
![WhatsApp Image 2025-02-16 at 9 54 17 PM](https://github.com/user-attachments/assets/a0b80abe-f668-4653-b7ae-213e80769ad9)
![WhatsApp Image 2025-02-16 at 9 51 39 PM](https://github.com/user-attachments/assets/a307cec1-5b02-4387-b392-c263bf81aecf)
![WhatsApp Image 2025-02-16 at 9 52 03 PM](https://github.com/user-attachments/assets/63297584-7a3b-450a-aa63-0ab9374515b0)



## Acuerdo de voluntades entre el grupo de estudiantes y su cliente
Actualmente la organización se encuentra realizando avances en la creación de contratos de prestación de servicios y acuerdos de confidencialidad para ser firmados por los integrantes del equipo.

En el transcurso del Sprint 1 ya debe estar clara la situación de los acuerdos pactados entre las partes.
