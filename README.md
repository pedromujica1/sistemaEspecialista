  ```bash
# Copiar arquivos para o FS16 (usando nome explícito e automático)
sudo ./fs16 copyin /dev/sdb1 main.c MAIN.C
sudo ./fs16 copyin /dev/sdb1 README.md
sudo ./fs16 copyin /dev/sdb1 Especificação-SistemaArquivos.pdf SPEC.PDF

# Listar conteúdo e verificar o espaço livre descontado
sudo ./fs16 list /dev/sdb1

# Extrair o PDF de volta para o HD e comparar o hash
sudo ./fs16 copyout /dev/sdb1 SPEC.PDF /tmp/spec_extraido.pdf
sha256sum Especificação-SistemaArquivos.pdf /tmp/spec_extraido.pdf
  ```

  ```bash
# Source HTTP (suporta o pico de 100 req/s vindas do Orion)
cygnus-ngsi.sources.http-source.threads = 50

# Channel em memória (folga de ~4 minutos caso o PostgreSQL fique lento)
cygnus-ngsi.channels.postgresql-channel.type = memory
cygnus-ngsi.channels.postgresql-channel.capacity = 25000
cygnus-ngsi.channels.postgresql-channel.transactionCapacity = 1000

# Sink PostgreSQL
cygnus-ngsi.sinks.postgresql-sink.type = com.telefonica.iot.cygnus.sinks.NGSIPostgreSQLSink
cygnus-ngsi.sinks.postgresql-sink.attr_persistence = row
cygnus-ngsi.sinks.postgresql-sink.batch_size = 500
cygnus-ngsi.sinks.postgresql-sink.batch_timeout = 2
cygnus-ngsi.sinks.postgresql-sink.batch_ttl = 5
  ```

# Sistema Especialista em Logística de Envio

Trabalho de Inteligência Artificial voltado ao desenvolvimento de um Sistema Especialista para tomada de decisão no envio de pedidos (Frota Própria vs. Terceirizada).

## Alunos
- Pedro Miotto Mujica
- Vinicius Castaman Giongo
- Gabriel Costa
- Pedro Moraes

---

## Configuração do Ambiente

### 1. Criar e ativar o ambiente virtual (venv)

* **Linux / macOS:**
  ```bash
  python3 -m venv venv
  source venv/bin/activate

* **Windows (PowerShell):**


  ```powershell
  python -m venv venv
  .\venv\Scripts\Activate.ps1

  ```

---

### 2. Instalar as dependências

Com o ambiente virtual ativado, execute:

```bash
pip install -r requirements.txt

```

---

## 3. Como Executar

Para iniciar o sistema especialista:

* **Interface Web:**
```bash
python app.py

```
Depois é só abrir http://localhost:5000 no navegador. O seletor "Carregar exemplo" preenche o formulário com os mesmos pedidos do modo demonstração.

* **Menu Interativo (terminal):**
```bash
python main.py

```

* **Rodar Pedidos de Exemplo (modo demonstração):**
```bash
python main.py --demo

```
