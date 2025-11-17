# Azure Speech Studio – Speech to Text & Text to Speech (Laboratório DIO)
📌 Sobre o Projeto

Este repositório documenta a prática realizada no laboratório da DIO utilizando o Azure Speech Studio, com foco nos recursos de Speech to Text (STT) e Text to Speech (TTS).
O objetivo foi explorar, na prática, como a inteligência artificial do Azure transforma áudio em texto e texto em áudio, entendendo possibilidades, limitações e cenários reais de uso.

### 🎯 Funcionalidades Testadas
🔊 1. Speech to Text (STT) – Conversão de fala para texto

Durante os testes, utilizei o recurso de STT para enviar pequenos trechos de áudio e observar o reconhecimento automático da fala.

✔ Resultados observados:

O sistema transcreveu frases simples com alta precisão.

A pontuação foi aplicada automaticamente (vírgulas, pontos, interrogações).

Palavras com pronúncia semelhante foram reconhecidas corretamente na maior parte do tempo.

Em áudios com ruído ao fundo, a precisão diminuiu, mas ainda manteve coerência.

Termos específicos ou nomes estrangeiros às vezes foram interpretados de forma errada — o que é esperado.

💡 Insight:

O STT é ideal para criação de legendas automáticas, transcrição de reuniões, gravação de notas de voz e automação de atendimento.

### 🗣️ 2. Text to Speech (TTS) – Geração de fala a partir de texto

Também testei o TTS escrevendo frases no painel e deixando o modelo gerar diferentes versões de áudio.

✔ Resultados observados:

As vozes neurais são extremamente naturais e fluidas.

O modelo permite ajustar velocidade, tom e estilo de fala.

Testei frases formais e informais – ambas foram reproduzidas com clareza.

Alterar o idioma funciona imediatamente, sem necessidade de ajustes técnicos.

O recurso de download facilita usar os áudios em vídeos, sistemas e automações.

💡 Insight:

O TTS é perfeito para criar narrações automáticas, assistentes virtuais, acessibilidade (leitura para pessoas com deficiência visual) e vídeos educacionais.

### 🧪 Exemplos Testados
### Speech to Text

Entrada:
🎤 Áudio com a frase:
"Olá, este é um teste de conversão de fala para texto usando o Azure."

Resultado:
📝 "Olá, este é um teste de conversão de fala para texto usando o Azure."

### Text to Speech

Entrada:
📝 "Este é um teste de geração de fala usando o Azure Speech Studio."

Resultado:
🔊 Áudio gerado com voz neural em tom natural e pronúncia clara.
