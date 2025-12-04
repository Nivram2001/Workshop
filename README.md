\# Previsão de Temperatura Média Mensal



Este projeto apresenta um notebook Python desenvolvido para realizar previsões mensais de temperatura do ar aqui na cidade da Praia, utilizando inteligência artificial com redes neurais do tipo LSTM, capazes de reconhecer padrões históricos e projetá-los para o futuro.



A solução integra:



\*   Coleta automática de dados históricos de temperatura dos últimos 25 anos, usando APIs meteorológicas gratuitas (\*\*Open-Mateo\*\*).



\*   Pré-processamento completo, com conversão dos dados brutos para médias mensais, normalização e preparação das sequências temporais.



Em seguida, o notebook realiza otimização automática de hiperparâmetros via Optuna, testando múltiplas arquiteturas LSTM para encontrar a configuração que produz o menor erro de previsão (MAE). Após identificar o melhor conjunto, o modelo é treinado e avaliado usando métricas como MAE e RMSE, alcançando um erro médio aproximado de 0,7°C.



Com o modelo treinado, o sistema:



\*   Gera previsões para os próximos 12 meses.



\*   Cria gráficos comparativos entre dados reais e previstos, incluindo histórico e projeções futuras.



\*   Exporta os resultados para CSV, permitindo análise externa ou uso em relatórios.



\*   Exibe visualizações claras e amigáveis diretamente no Google Colab, podendo carregar ou salvar modelos prontos.



No conjunto, o notebook funciona como um pipeline completo de previsão de séries temporais climáticas, englobando coleta, processamento, otimização, treinamento, avaliação e visualização.

