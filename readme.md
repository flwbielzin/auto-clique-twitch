# �� Twitch Auto Clique

> **Automatizador de cliques para Twitch** - Ferramenta para automatizar interações na plataforma Twitch de forma segura e controlada.

![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/Status-Funcional-brightgreen.svg)

## 📋 Índice

- [�� Sobre o Projeto](#-sobre-o-projeto)
- [✨ Funcionalidades](#-funcionalidades)
- [🚀 Como Usar](#-como-usar)
- [⚙️ Instalação](#️-instalação)
- [🔧 Configuração](#-configuração)
- [📱 Interface](#-interface)
- [⚠️ Avisos Importantes](#️-avisos-importantes)
- [🛠️ Desenvolvimento](#️-desenvolvimento)
- [�� Licença](#-licença)

## �� Sobre o Projeto

O **Twitch Auto Clique** é uma ferramenta desenvolvida em Python que permite automatizar cliques na plataforma Twitch de forma segura e controlada. Ideal para streamers que desejam automatizar interações como follows, subscribes ou outros botões da plataforma.

### �� Características

- **Interface moderna** com cores da Twitch
- **Captura de posição** do mouse
- **Configuração de intervalo** personalizável
- **Monitoramento em tempo real** de cliques e tempo
- **Teste de funcionalidade** antes do uso
- **Tratamento de erros** robusto
- **Threading seguro** para não travar a interface

## ✨ Funcionalidades

### �� Captura de Posição

- Clique no botão "Escolher Posição"
- Posicione o mouse no botão desejado da Twitch
- Pressione 'G' para salvar a posição
- Visualização das coordenadas capturadas

### ⏰ Configuração de Intervalo

- Defina o tempo entre cliques (em segundos)
- Recomendado: 30-60 segundos para não ser detectado
- Validação de entrada numérica
- Atualização em tempo real

### ▶️ Clique Automático

- Inicie a automação com um clique
- Contador de cliques em tempo real
- Timer de execução
- Parada segura a qualquer momento

### �� Teste de Funcionalidade

- Teste único antes de usar
- Verificação da posição capturada
- Feedback visual imediato

### 📊 Monitoramento

- Contador de cliques realizados
- Tempo de execução
- Status em tempo real
- Indicadores visuais de estado

## 🚀 Como Usar

### �� Pré-requisitos

1. **Python 3.7+** instalado
2. **Bibliotecas necessárias** (veja instalação)
3. **Permissões de administrador** (recomendado)

### 🎮 Passo a Passo

1. **🎯 Escolher Posição**

   ```
   • Clique em "Escolher Posição"
   • Posicione o mouse no botão da Twitch
   • Pressione 'G' para salvar
   ```

2. **⏰ Configurar Intervalo**

   ```
   • Digite o tempo entre cliques
   • Clique em "Atualizar"
   ```

3. **🧪 Testar (Opcional)**

   ```
   • Clique em "Testar Clique"
   • Verifique se a posição está correta
   ```

4. **▶️ Iniciar Automação**

   ```
   • Clique em "Iniciar"
   • Acompanhe o progresso
   ```

5. **⏹️ Parar**
   ```
   • Clique em "Parar" a qualquer momento
   ```

## ⚙️ Instalação

### 🔧 Instalação Manual

1. **Clone o repositório:**

   ```bash
   git clone https://github.com/seu-usuario/twitch-auto-clique.git
   cd twitch-auto-clique
   ```

2. **Instale as dependências:**

   ```bash
   pip install pyautogui keyboard
   ```

3. **Execute o programa:**
   ```bash
   python auto-live.py
   ```

### 📦 Dependências

```txt
pyautogui==0.9.54
keyboard==0.13.5
tkinter (incluído no Python)
threading (incluído no Python)
datetime (incluído no Python)
```

### 🚀 Executável

Para criar um executável:

1. **Instale o auto-py-to-exe:**

   ```bash
   pip install auto-py-to-exe
   ```

2. **Configure e converta:**
   ```bash
   auto-py-to-exe
   ```

**Configurações recomendadas:**

- ✅ Onefile
- ❌ Console Window
- ✅ Upx Compression
- Nome: "Twitch Auto Clique"

## 🔧 Configuração

### 🎨 Personalização

O programa usa as cores oficiais da Twitch:

```python
COLORS = {
    "primary": "#9146FF",    # Roxo principal
    "secondary": "#772CE8",  # Roxo secundário
    "success": "#00FF00",    # Verde
    "danger": "#FF0000",     # Vermelho
    "light": "#F0F0FF",      # Fundo claro
    "dark": "#18181B",       # Cinza escuro
}
```

### ⚙️ Configurações de Segurança

```python
# Configurações PyAutoGUI
pyautogui.FAILSAFE = True    # Para parar com mouse no canto
pyautogui.PAUSE = 0.1        # Pausa entre ações
```

## 📱 Interface

### 🎮 Layout
