---
cdd_version: 0.16.3
cdd_commit: 5d8e6e3
producto: PTE
complementario: ../PrintThermal_Motor_Maui-Emulator.Documentacion
inputs: versionados
visibilidad: {principal: publico, complementario: publico}
siglas: [PNG, RFCOMM, 58HB6, PTE]
terminos: ../PrintThermal_Motor_Maui-Emulator.Private/Terminos-Privados.txt
esqueleto: nuevo
conocimientos:
  - Logica-De-Decision
  - Cadena-De-Consecuencias
  - Estilo-Web
consulta:
  - DocsAsCode-Designing-Specification@IA.Knowledge.Base 1.5 fe51898
estilo: Estilo-Web
ajustes: []
estructura:
  - CDD/CDD.lock.md
  - AGENTS.md
  - ENTREGA.md
  - '*.sln'
  - '*.slnx'
  - '**/*.csproj'
  - Directory.Build.props
  - README.md
  - LICENSE
  - .gitignore
  - .github/workflows/cdd.yml
  - CDD/Testimonios/**
requiere_maqueta: false
---
# Lock de la norma CDD

Fija la versión de la norma con la que se gobierna este producto. No contiene reglas.

- `cdd_commit`: `git -C <norma CDD> rev-parse --short HEAD` medido el 2026-12-10 (v0.16.1). La norma CDD es un repositorio privado.
- `consulta:`: commit de la base de conocimientos privada medido el 2026-11-27 (`git rev-parse --short HEAD`, en `origin/main`); la decisión está en `CDD/Corpus/Decisiones/ADR-0007-Documentacion-Como-Codigo-Para-Agentes.md`. Es el único lugar publicado que nombra la base: la compuerta `ancla` exige la forma literal `Alias@<nombre de la base> <versión> <commit>` en cada entrada de `consulta:` (DEC-006).
- `visibilidad:`: leída del remoto el 2026-12-10, sin sesión (la página del principal y la del complementario responden 200). `siglas:`: las que pide el mapa de la migración a 0.16.1 (07-Migrar §11.2). `terminos:`: la lista de `PrintThermal_Motor_Maui-Emulator.Private`, que lee el gancho pre-push.
- `estilo:` y `requiere_maqueta:`: `CDD/Corpus/Decisiones/DEC.md`.
