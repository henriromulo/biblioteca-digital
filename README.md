# biblioteca-digital

# Biblioteca Digital

Projeto pessoal de desenvolvimento de uma biblioteca digital privada, hospedada em infraestrutura própria utilizando Proxmox VE.

## Objetivo

Construir uma plataforma web para organização, catalogação, consulta e leitura de livros, apostilas, manuais e documentos digitais dentro da rede local.

O projeto também tem como objetivo documentar a implantação de uma infraestrutura própria, incluindo armazenamento, virtualização, serviços Linux e desenvolvimento de aplicações web.

## Arquitetura planejada

- **Virtualização:** Proxmox VE 9.2.2
- **Sistema do container:** Debian 13
- **Virtualização de serviços:** LXC
- **Armazenamento:** HDD dedicado com sistema de arquivos ext4
- **Backend:** Python + FastAPI
- **Frontend:** HTML, CSS e JavaScript
- **Banco de dados:** SQLite

## Armazenamento

O acervo será mantido em um disco físico separado do sistema operacional e da aplicação.

- Ponto de montagem: `/mnt/biblioteca`
- Sistema de arquivos: ext4
- Identificação: UUID
- Montagem persistente: `/etc/fstab`

## Funcionalidades planejadas

- Catalogação de livros e documentos.
- Organização por categorias e subcategorias.
- Pesquisa por título, autor e assunto.
- Consulta e leitura de arquivos PDF.
- Cadastro de usuários e perfis de acesso.
- Favoritos e histórico de leitura.
- Interface web acessível pela rede local.

## Estrutura do projeto

```text
biblioteca-digital/
├── docs/
├── scripts/
├── app/
├── README.md
└── .gitignore
```

## Etapas de desenvolvimento

- [x] Preparação do HDD.
- [x] Criação da partição GPT.
- [x] Formatação em ext4.
- [x] Configuração da montagem persistente.
- [x] Criação das primeiras categorias e diretórios.
- [ ] Documentação da infraestrutura.
- [ ] Criação do container LXC.
- [ ] Configuração do ambiente Python.
- [ ] Desenvolvimento do backend.
- [ ] Desenvolvimento do frontend.
- [ ] Implementação do catálogo.
- [ ] Testes e validação.

## Documentação

Os procedimentos técnicos, comandos, configurações e decisões arquiteturais serão registrados no diretório `docs/`.

## Observação

Este projeto está em desenvolvimento. As configurações descritas representam a arquitetura planejada ou as etapas já executadas, conforme indicado em cada documento.
