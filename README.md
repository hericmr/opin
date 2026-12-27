# Observatório dos Professores Indígenas do Estado de São Paulo (OPIN)

Plataforma pública de mapeamento e documentação de escolas indígenas de São Paulo. Projeto da Licenciatura Intercultural Indígena (LINDI/UNIFESP), no âmbito da Ação Saberes Indígenas na Escola.

[Site](https://opin.unifesp.br/) · [Nota técnica (DOI)](https://doi.org/10.5281/zenodo.25247345) · [MEC RED](https://mecred.mec.gov.br/recurso/371878)

O OPIN reúne mapas, histórias, materiais pedagógicos e produções audiovisuais. O conteúdo é de autoria dos professores indígenas vinculados à LINDI/UNIFESP. A plataforma foi desenvolvida por Héric Moura.

## Funcionalidades

- **Mapa interativo** — Localização e contexto geográfico de escolas e territórios indígenas
- **Painéis de dados** — Indicadores e estatísticas por escola, região e diretoria
- **Busca e filtros** — Pesquisa por nome, localidade e atributos relevantes
- **Responsividade** — Layout otimizado para desktop e celular
- **Dados colaborativos** — Maior transparência e atualização contínua

## Tecnologias

| Camada | Tecnologia |
|--------|------------|
| Frontend | React 19 + Vite |
| Estilos | Tailwind CSS 4 |
| Mapas | OpenLayers + Mapbox GL |
| Backend | PostgREST (Dockerizado) |
| Banco de dados | PostgreSQL 16 |
| Testes | Jest + React Testing Library |

## Início Rápido

### Pré-requisitos

- Docker e Docker Compose
- Node.js 20+ (somente para desenvolvimento local sem Docker)

### Executando localmente

Consulte o [guia de instalação](docs/Guia%20para%20Instala%C3%A7%C3%A3o.md). O arquivo `.env.example` não está disponível neste repositório; a configuração precisa ser fornecida antes da execução. Não publique credenciais.

```bash
# Criar arquivo de ambiente
# Iniciar containers após configurar o ambiente conforme o guia de instalação
make up
```

### URLs principais

- Site: `http://localhost:8080/opin/`
- API: `http://localhost:8080/opin/rest/v1/`

### Comandos úteis

```bash
make down          # Parar e remover containers; confirme os efeitos em volumes
make reset-db      # Remove o banco local; faça backup antes
make prod-up       # Iniciar em produção
```

## Estrutura do Projeto

```text
src/
├── components/    # Componentes React (mapa, painéis, etc.)
├── hooks/         # Hooks personalizados
├── services/      # Cliente e chamadas de API
├── data/          # Dados estáticos e formatos
└── utils/         # Funções utilitárias e helpers
```

## Documentação

- [Guia de Instalação](docs/Guia%20para%20Instala%C3%A7%C3%A3o.md)
- [Guia do Administrador](docs/GUIA_ADMINISTRADOR.md)

## Licença

O código-fonte está sob licença MIT, conforme [LICENSE](LICENSE). Essa licença não se estende automaticamente aos dados, textos, imagens, vídeos e materiais produzidos pelas comunidades e pelos professores indígenas. A nota técnica publicada no Zenodo e na MEC RED tem licença CC BY 4.0.
