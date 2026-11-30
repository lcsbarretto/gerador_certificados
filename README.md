# 🔒 Gerador de Certificados Autoassinados

Aplicativo desktop desenvolvido em **Python + Tkinter** para criar certificados autoassinados nos formatos `.key`, `.crt` e `.pfx`, com suporte a múltiplos endereços IP e DNS names.

<p align="center">
  <img src="icone.png" alt="Ícone do aplicativo" width="128">
</p>

## ✨ Funcionalidades

- Geração de `.key` (chave privada), `.crt` (certificado) e `.pfx` (PKCS#12).
- Suporte a múltiplos endereços IP (IPv4 e IPv6).
- Suporte a múltiplos DNS names, incluindo certificados curinga (`*.empresa.local`).
- Senha do PFX opcional: permite gerar arquivos protegidos por senha ou sem senha.
- Definição automática do alias interno do PFX com base no nome informado.
- Exportação PKCS#12 utilizando OpenSSL, com parâmetros de criptografia compatíveis com aplicações Java e Tomcat.
- Nome dos arquivos, validade (em dias) e pasta de destino configuráveis.
- Validação dos campos e confirmação antes de sobrescrever arquivos existentes.
- Interface gráfica responsiva, com redimensionamento e rolagem.
- Possibilidade de empacotamento em um único executável `.exe` para Windows.

## 📋 Requisitos

- Python 3.9 ou superior.
- Biblioteca [`cryptography`](https://pypi.org/project/cryptography/).
- [OpenSSL](https://openssl-library.org/) instalado e disponível na variável de ambiente `PATH`.

O OpenSSL é utilizado na exportação dos arquivos PKCS#12 (`.pfx`), garantindo maior compatibilidade com aplicações que utilizam Java, Spring Boot e Tomcat.

Para verificar se o OpenSSL está instalado, execute:

```bash
openssl version
```

No Linux, o Tkinter pode precisar ser instalado separadamente:

```bash
sudo apt install python3-tk
```

## 🚀 Como executar

```bash
# 1. Clone o repositório
git clone https://github.com/SEU_USUARIO/gerador-certificados.git
cd gerador-certificados

# 2. Crie um ambiente virtual (opcional)
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux/macOS
# source .venv/bin/activate

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Execute o aplicativo
python gerador_certificados.py
```

> **Importante:** para executar o aplicativo, é necessário que o OpenSSL esteja instalado e acessível pelo PATH do sistema. A biblioteca `cryptography` é utilizada na geração da chave privada e do certificado.

## 🖥️ Como usar

1. Informe um ou mais endereços IP e/ou DNS names. É necessário preencher pelo menos um dos campos.
2. Defina o nome dos arquivos, sem extensão.
3. Informe uma senha para o PFX ou deixe o campo em branco para gerar sem senha.
4. Configure a validade do certificado em dias.
5. Escolha a pasta de destino.
6. Clique em **Gerar certificados**.

Serão criados três arquivos na pasta selecionada:

| Arquivo | Conteúdo |
|---|---|
| `nome.key` | Chave privada RSA 2048 bits, em formato PEM |
| `nome.crt` | Certificado X.509 autoassinado, em formato PEM |
| `nome.pfx` | Chave privada e certificado no formato PKCS#12 |

### Detalhes técnicos do certificado

- Algoritmo de chave: RSA 2048 bits.
- Algoritmo de assinatura: SHA-256.
- Subject Alternative Name (SAN): todos os DNS names e endereços IP informados.
- Common Name (CN): primeiro DNS name informado ou primeiro IP, caso não exista DNS.
- Uso estendido: autenticação de servidor (`serverAuth`).
- Basic Constraints: `CA:FALSE`.
- Validade configurável em dias.

### Detalhes da exportação PFX

A exportação do arquivo `.pfx` é realizada pelo OpenSSL utilizando:

| Parâmetro | Configuração |
|---|---|
| Formato | PKCS#12 |
| Alias | Nome informado na geração |
| Criptografia da chave | AES-256-CBC |
| Criptografia do certificado | AES-256-CBC |
| Algoritmo de integridade | SHA-256 |
| Senha | Opcional |

O alias interno é definido automaticamente com base no nome dos arquivos.

Exemplo: ao informar `suricato-face`, o PFX será gerado com o alias interno `suricato-face`.

Essa configuração permite utilizar o certificado em aplicações Java, Spring Boot e Tomcat que exigem uma entrada `PrivateKeyEntry` no Keystore.

## ☕ Compatibilidade com Java / Spring Boot

Para aplicações Java que utilizam HTTPS, o arquivo PFX pode ser configurado no `application.properties`:

```properties
server.ssl.enabled=true
server.ssl.key-store=classpath:suricato-face.pfx
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=SUA_SENHA
server.ssl.key-alias=suricato-face
```

Se o PFX foi gerado sem senha, deixe a propriedade de senha vazia conforme o comportamento esperado pela aplicação.

Para verificar o conteúdo do PFX utilizando o Java Keytool:

```bash
keytool -list -v -storetype PKCS12 -keystore certificado.pfx
```

O resultado esperado é uma entrada do tipo:

```text
Alias name: suricato-face
Entry type: PrivateKeyEntry
```

## 📦 Gerando o executável (.exe)

No Windows, com Python instalado, execute o arquivo `build.bat`.

Ou utilize os comandos manualmente:

```bat
py -m pip install cryptography pyinstaller

py -m PyInstaller --noconfirm --clean --onefile --windowed ^
  --name "GeradorCertificados" ^
  --icon "icone.ico" ^
  --add-data "icone.ico;." ^
  --add-data "icone.png;." ^
  gerador_certificados.py
```

O executável será criado em:

```text
dist\GeradorCertificados.exe
```

> **Atenção:** o executável utiliza o OpenSSL instalado no computador de destino. Portanto, o OpenSSL também precisa estar instalado e disponível no PATH da máquina onde o aplicativo será executado.

Alguns antivírus podem identificar executáveis gerados pelo PyInstaller em modo `--onefile` como suspeitos. Caso isso aconteça, considere utilizar `--onedir`.

## 🔐 Confiando no certificado

Como o certificado é autoassinado, navegadores e sistemas não o reconhecem automaticamente como confiável.

Para evitar avisos de segurança, é necessário instalar o arquivo `.crt` nas máquinas clientes, na área de certificados raiz confiáveis, conforme o sistema operacional utilizado.

No Windows, por exemplo, o certificado pode ser instalado em:

**Certificados - Computador Local → Autoridades de Certificação Raiz Confiáveis → Certificados.**

A instalação deve ser realizada apenas quando houver confiança na origem do certificado.

## ⚠️ Segurança

- A chave privada (`.key`) é gerada e armazenada sem senha. Proteja o arquivo contra acesso não autorizado.
- O PFX pode ser gerado sem senha, mas essa opção reduz a proteção do arquivo. Prefira utilizar uma senha sempre que possível.
- Nunca envie arquivos `.key`, `.pfx` ou chaves privadas para o repositório GitHub.
- O arquivo `.gitignore` deve ignorar esses arquivos.
- Certificados autoassinados são indicados principalmente para testes, desenvolvimento e ambientes internos.
- Para serviços públicos em produção, prefira certificados emitidos por uma autoridade certificadora reconhecida.

## 📁 Estrutura do projeto

```text
.
├── gerador_certificados.py   # Aplicativo e geração dos certificados
├── build.bat                 # Script para gerar o executável
├── requirements.txt          # Dependências Python
├── icone.ico                 # Ícone do executável
├── icone.png                 # Ícone da interface
├── .gitignore
└── README.md
```

## 📄 Licença

Este projeto está licenciado sob a licença MIT.

Você pode utilizar, copiar, modificar, distribuir e comercializar o software, desde que mantenha os avisos de copyright e a licença original.

Consulte o arquivo [LICENSE](LICENSE) para acessar os termos completos da licença.
