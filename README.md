# 🎬 Agente de IA para Criação de Conteúdo

Um sistema inteligente de criação de conteúdo que utiliza IA para gerar roteiros de Reels modelados a partir do estilo de criadores de conteúdo reais. O agente analisa transcrições de vídeos, pesquisa informações na web e cria conteúdo personalizado imitando o tom, vocabulário e estrutura de criadores específicos.

## 📋 Índice

- [Visão Geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [Arquitetura](#-arquitetura)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Configuração](#-configuração)
- [Como Usar](#-como-usar)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Tecnologias](#-tecnologias)
- [Fluxo de Trabalho](#-fluxo-de-trabalho)

## 🎯 Visão Geral

Este projeto implementa um agente de IA copywriter que:
- Transcreve vídeos de criadores de conteúdo usando Whisper (Groq API)
- Armazena e analisa o estilo de escrita de diferentes criadores
- Pesquisa informações na web para enriquecer o conteúdo
- Gera roteiros de Reels (150-250 palavras) imitando o estilo do criador escolhido
- Oferece uma interface web interativa via Playground

## ✨ Funcionalidades

### 🎤 Transcrição Automática
- Extração de áudio de vídeos MP4 usando FFmpeg
- Transcrição de alta qualidade com Whisper Large V3 (Groq)
- Suporte para múltiplos criadores de conteúdo
- Armazenamento em JSON para rápido acesso

### 🤖 Agente Copywriter Inteligente
- **Pesquisa Inteligente**: Busca automatizada de informações na web usando Tavily
- **Análise de Estilo**: Compreende e replica o estilo de escrita de criadores
- **Geração de Hooks**: Cria 10+ opções de hooks impactantes para o início do Reel
- **Roteiros Personalizados**: Gera roteiros completos imitando:
  - Comprimento e ritmo das frases
  - Vocabulário específico
  - Tom e personalidade
  - Estrutura narrativa

### 💾 Histórico e Persistência
- Armazenamento de conversas em SQLite
- Histórico das últimas 10 interações
- Recuperação de contexto entre sessões

### 🌐 Interface Web
- Playground interativo na porta 8000
- Visualização de chamadas de ferramentas
- Interface amigável para testar o agente

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────────────┐
│                    Agent (GPT-5-nano)                    │
│  ┌────────────────────────────────────────────────────┐ │
│  │              Copywriter Instructions               │ │
│  │  • Pesquisa Web • Análise de Estilo • Geração     │ │
│  └────────────────────────────────────────────────────┘ │
│                          │                               │
│         ┌────────────────┼────────────────┐             │
│         │                │                │             │
│    ┌────▼───┐     ┌─────▼──────┐    ┌───▼───┐         │
│    │ Tavily │     │Transcription│    │ SQLite│         │
│    │ Search │     │   Reader    │    │Storage│         │
│    └────────┘     └─────────────┘    └───────┘         │
└─────────────────────────────────────────────────────────┘
                         │
            ┌────────────┴────────────┐
            │                         │
       ┌────▼──────┐          ┌──────▼──────┐
       │Transcripter│          │  Playground │
       │  (Groq)    │          │   (Web UI)  │
       └────────────┘          └─────────────┘
```

## 📦 Pré-requisitos

- Python 3.12+
- FFmpeg (para extração de áudio)
- Chaves de API:
  - OpenAI API Key (GPT-5-nano)
  - Groq API Key (Whisper)
  - Tavily API Key (pesquisa web)

## 🚀 Instalação

### 1. Clone o repositório
```bash
git clone https://github.com/fbressa/criador_de_conteudo.git
cd criador_de_conteudo
```

### 2. Instale o FFmpeg

**Windows (usando Chocolatey):**
```powershell
choco install ffmpeg
```

**Windows (manual):**
1. Baixe do site oficial: https://ffmpeg.org/download.html
2. Extraia e adicione ao PATH do sistema

**Linux:**
```bash
sudo apt-get install ffmpeg  # Ubuntu/Debian
```

**macOS:**
```bash
brew install ffmpeg
```

### 3. Instale as dependências Python
```bash
cd "Agente de IA para criação de conteúdo"
pip install -e .
```

## ⚙️ Configuração

### 1. Configure as variáveis de ambiente

Crie um arquivo `.env` na pasta `Agente de IA para criação de conteúdo`:

```env
OPENAI_API_KEY=sua_chave_openai_aqui
GROQ_API_KEY=sua_chave_groq_aqui
TAVILY_API_KEY=sua_chave_tavily_aqui
```

### 2. Organize seus vídeos

Coloque os vídeos MP4 na estrutura:
```
videos/
├── jeffnippard/
│   ├── video1.mp4
│   └── video2.mp4
├── kallaway/
│   └── video1.mp4
└── rourkeheath/
    └── video1.mp4
```

## 🎮 Como Usar

### Passo 1: Transcrever Vídeos

Execute o script de transcrição para processar todos os vídeos:

```bash
python transcripter.py
```

Este processo irá:
- Extrair áudio de cada vídeo
- Transcrever usando Whisper Large V3
- Salvar em `transcriptions.json`

### Passo 2: Iniciar o Agente

Inicie o playground do agente:

```bash
python agent.py
```

O servidor estará disponível em: `http://localhost:8000`

### Passo 3: Criar Conteúdo

No playground, siga o fluxo:

1. **Solicite uma pesquisa:**
   ```
   "Preciso criar um Reel sobre suplementação de creatina"
   ```

2. **O agente irá:**
   - Pesquisar informações relevantes na web
   - Apresentar um relatório detalhado
   - Solicitar qual criador você deseja modelar

3. **Escolha o criador:**
   ```
   "Quero modelar o jeffnippard"
   ```

4. **Receba 10+ opções de hooks:**
   - O agente analisa o estilo do criador
   - Gera múltiplas opções de abertura

5. **Selecione um hook e receba o roteiro completo:**
   - Roteiro de 150-250 palavras
   - Estilo fiel ao criador escolhido
   - Conteúdo em inglês

## 📁 Estrutura do Projeto

```
criador_de_conteudo/
├── Agente de IA para criação de conteúdo/
│   ├── agent.py                    # Agente principal com configuração
│   ├── transcripter.py             # Script de transcrição de vídeos
│   ├── transcription_reader.py     # Ferramentas de leitura de transcrições
│   ├── video_understander.py       # Agente de processamento de vídeo
│   ├── pyproject.toml              # Dependências do projeto
│   ├── transcriptions.json         # Base de transcrições (gerado)
│   ├── .env                        # Variáveis de ambiente (criar)
│   │
│   ├── prompts/
│   │   └── copywriter.md           # Instruções detalhadas do agente
│   │
│   ├── tmp/
│   │   └── storage.db              # Banco SQLite (gerado)
│   │
│   └── videos/                     # Vídeos organizados por criador
│       ├── jeffnippard/
│       ├── kallaway/
│       └── rourkeheath/
│
└── README.md                       # Este arquivo
```

## 🛠️ Tecnologias

| Tecnologia | Uso | Versão |
|-----------|-----|--------|
| **Agno** | Framework de agentes de IA | 1.5.0 |
| **OpenAI GPT-5-nano** | Modelo de linguagem principal | - |
| **Groq (Whisper Large V3)** | Transcrição de áudio | 0.4.0+ |
| **Tavily** | Pesquisa na web | 0.7.10+ |
| **FFmpeg** | Processamento de vídeo/áudio | - |
| **SQLite** | Armazenamento de histórico | via SQLAlchemy 2.0+ |
| **FastAPI** | Servidor web do playground | 0.116.1+ |
| **Python-dotenv** | Gerenciamento de variáveis de ambiente | 1.1.1+ |

## 🔄 Fluxo de Trabalho

### 1️⃣ Fase de Pesquisa
```
Usuário solicita tópico
    ↓
Agente define queries de pesquisa
    ↓
Tavily busca informações na web
    ↓
Agente analisa e compila relatório
    ↓
Apresenta fatos curiosos e dados
```

### 2️⃣ Fase de Seleção
```
Usuário escolhe criador
    ↓
Agente lista criadores disponíveis
    ↓
Carrega transcrições do criador
    ↓
Analisa padrões de escrita
```

### 3️⃣ Fase de Criação
```
Agente gera 10+ hooks
    ↓
Usuário seleciona hook preferido
    ↓
Agente cria roteiro completo
    ↓
Roteiro em estilo do criador (150-250 palavras)
```

## 📝 Exemplo de Uso

### Entrada:
```
"Crie um Reel sobre os benefícios da creatina, modelando o jeffnippard"
```

### Processo:
1. ✅ Pesquisa sobre creatina (estudos, benefícios, dosagem)
2. ✅ Análise do estilo jeffnippard (científico, baseado em evidências)
3. ✅ Geração de 10 hooks diferentes
4. ✅ Criação do roteiro final

### Saída:
- Relatório de pesquisa com referências
- 10+ opções de hooks
- Roteiro completo de 150-250 palavras
- Estilo fiel ao criador escolhido

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para:
- Reportar bugs
- Sugerir novas funcionalidades
- Enviar pull requests
- Adicionar novos criadores

## 📄 Licença

Este projeto é de uso educacional e demonstrativo.

## 👤 Autor

**fbressa**
- GitHub: [@fbressa](https://github.com/fbressa)

---

**Nota:** Este projeto utiliza IA generativa e deve ser usado de forma responsável, respeitando direitos autorais e dando crédito aos criadores originais quando apropriado.
