# Preparação do armazenamento — HDD da Biblioteca

## 1. Objetivo

Preparar um disco físico dedicado ao armazenamento dos livros, apostilas, manuais e documentos da Biblioteca Digital.

A proposta é manter os arquivos separados do sistema operacional Proxmox e da futura aplicação hospedada em container LXC.

> [!CAUTION]
> Este documento registra procedimentos já executados. Os comandos de particionamento e formatação são destrutivos. Não os execute novamente sem identificar e confirmar cuidadosamente o disco de destino.

## 2. Ambiente

| Item | Informação |
|---|---|
| Hipervisor | Proxmox VE 9.2.2 |
| Sistema operacional | Debian 13 |
| Disco | Samsung HM320II |
| Dispositivo identificado | `/dev/sdd` |
| Capacidade apresentada | 298,1 GiB |
| Partição | `/dev/sdd1` |
| Tabela de partição | GPT |
| Sistema de arquivos | ext4 |
| Rótulo | BIBLIOTECA |

## 3. Preparação do sistema

Durante a preparação, foi identificada a utilização dos repositórios Enterprise do Proxmox, que retornavam erro de autenticação por ausência de assinatura.

Os arquivos dos repositórios Enterprise foram desabilitados por renomeação:

```bash
mv /etc/apt/sources.list.d/pve-enterprise.sources /etc/apt/sources.list.d/pve-enterprise.sources.disabled

mv /etc/apt/sources.list.d/ceph.sources /etc/apt/sources.list.d/ceph.sources.disabled
```

Foi configurado o repositório PVE No-Subscription:

```text
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

Atualização dos índices:

```bash
apt update
```

Instalação do utilitário de particionamento:

```bash
apt install parted -y
```

## 4. Identificação do disco

Antes de qualquer alteração, foi verificada a identificação do dispositivo:

```bash
lsblk
```

O disco destinado à biblioteca foi identificado como `/dev/sdd`.

**Atenção:** nomes como `/dev/sdd` podem mudar dependendo da ordem de reconhecimento dos discos. Sempre confirme o modelo e a capacidade antes de executar comandos de particionamento ou formatação.

## 5. Criação da tabela GPT

Com o disco correto identificado, foi criada a tabela de partição GPT:

```bash
parted /dev/sdd --script mklabel gpt
```

A GPT permite organizar as partições do disco.

## 6. Criação da partição

Foi criada uma partição ocupando todo o espaço disponível:

```bash
parted /dev/sdd --script mkpart primary ext4 0% 100%
```

Verificação:

```bash
lsblk /dev/sdd
```

Partição resultante:

```text
sdd
└── sdd1
```

## 7. Formatação em ext4

Foi criado o sistema de arquivos ext4 com o rótulo BIBLIOTECA:

```bash
mkfs.ext4 -L BIBLIOTECA /dev/sdd1
```

Verificação:

```bash
lsblk -f /dev/sdd
```

Resultado identificado:

```text
sdd
└── sdd1 ext4 1.0 BIBLIOTECA f6d6366e-e627-4466-af61-c198c5e70318
```

UUID da partição:

```text
f6d6366e-e627-4466-af61-c198c5e70318
```

## 8. Criação do ponto de montagem

Foi criado o diretório que representa o ponto de acesso ao disco:

```bash
mkdir -p /mnt/biblioteca
```

## 9. Configuração da montagem persistente

Foi editado o arquivo:

```bash
nano /etc/fstab
```

Adicionada a seguinte linha:

```text
UUID=f6d6366e-e627-4466-af61-c198c5e70318 /mnt/biblioteca ext4 defaults,nofail 0 2
```

### Explicação dos parâmetros

- `UUID`: identificação persistente da partição.
- `/mnt/biblioteca`: ponto de montagem.
- `ext4`: sistema de arquivos.
- `defaults`: opções padrão de montagem.
- `nofail`: permite que o sistema inicialize mesmo se o disco não estiver disponível.
- `0`: não incluir no mecanismo de dump.
- `2`: ordem de verificação do sistema de arquivos no boot.

## 10. Teste da montagem

Foi executado:

```bash
mount -a
```

Em seguida, foi solicitada a atualização das configurações do systemd:

```bash
systemctl daemon-reload
```

Verificação do ponto de montagem:

```bash
findmnt /mnt/biblioteca
```

Resultado:

```text
TARGET          SOURCE    FSTYPE OPTIONS
/mnt/biblioteca /dev/sdd1 ext4   rw,relatime
```

Verificação da capacidade:

```bash
df -h /mnt/biblioteca
```

Resultado:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdd1       293G  2.1M  278G   1% /mnt/biblioteca
```

## 11. Criação da estrutura inicial

Foi criada a estrutura inicial de diretórios utilizando `mkdir -p`.

A estrutura contempla categorias como:

- Livros
- Apostilas
- Documentação
- Manuais

A classificação completa do acervo permanece em planejamento e poderá ser ampliada.

## 12. Resultado final

O disco foi particionado, formatado e montado com sucesso.

Estado atual:

- HDD dedicado à biblioteca.
- Partição GPT criada.
- Sistema de arquivos ext4 operacional.
- Montagem persistente configurada.
- Diretório `/mnt/biblioteca` disponível.
- Estrutura inicial do acervo criada.

## 13. Próxima etapa

Preparar o container LXC Debian 13 e configurar o acesso ao armazenamento físico por meio de bind mount, mantendo os arquivos independentes do ciclo de vida do container.