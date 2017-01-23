# Visão Geral

O Aplicativo Android é um componente importante do projeto,criado para fornecer os serviços mobile de localização do circular. A aplicação fornecerá por meio de uma interface gráfica uma série de serviços aos usuários, que além de mostrar onde os ônibus estão localizados no mapa em tempo real, fornece detalhes de informações dos sensores posicionados pelo Projeto como informações de lotação, temperatura, sensação térmica, velocidade, ambientais, etc.

# Versões do aplicativo

## versão 1.0 beta:
Versão inicial e de testes do aplicativo, dispõe um mapa do Google com a localização dos circulares e informações de conexão com o broker. além de uma barra superior com o título do aplicativo.

### interface gráfica da tela incial

![](https://github.com/lasseufpa/circular/blob/master/AndroidApp/device-2017-01-22-142129.png?raw=true)

# Estrutura da aplicação

## MapActivity

Atividade principal que representa a tela inicial da aplicação

## MqttConnect

Classe responsável por manter conexão com o broker e receber mensagens de atualização da localização de circulares

