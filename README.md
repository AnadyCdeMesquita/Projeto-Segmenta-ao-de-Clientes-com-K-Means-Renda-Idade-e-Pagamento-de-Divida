# Projeto-Segmenta-ao-de-Clientes-com-K-Means-Renda-Idade-e-Pagamento-de-Divida
Projeto de aprendizado não supervisionado que agrupa clientes pelo perfil de renda presumida e idade, e depois verifica como cada grupo se comporta em relação ao pagamento da dívida.
Objetivo

Identificar segmentos de clientes com características semelhantes e entender qual deles tem maior ou menor propensão a pagar a dívida, apoiando decisões como priorização de cobrança e oferta de condições.

Dados

Arquivo pagamento.csv, com 400 registros e 3 colunas:

Coluna	Tipo	Descrição
Pagou_Divida	int (0/1)	Indica se o cliente pagou a dívida
Renda_Presumida	float	Renda estimada do cliente
Idade	int	Idade do cliente

Após a remoção de linhas duplicadas, restam 367 clientes.

Metodologia
Limpeza: verificação e remoção de linhas duplicadas.
Seleção de variáveis: apenas Renda_Presumida e Idade entram no modelo. Pagou_Divida é usada somente para perfilar os clusters depois.
Padronização: StandardScaler (média 0, desvio 1), pois o K-Means é baseado em distância.
Escolha do número de clusters (k): método do cotovelo (inércia) e silhouette médio para k de 2 a 10.
Modelo final: KMeans com n_init=50 e random_state=42. Os clusters são renumerados por renda média crescente.
Análise dos clusters: gráfico de dispersão Idade x Renda com centróides na escala original, perfil estatístico por grupo, boxplots e taxa de pagamento por cluster.
Resultados (modelo com K = 3)

Silhouette final: 0.369.

Cluster	Clientes	Idade média	Renda média	Taxa de pagamento
0	112	47,2	R$ 4.597	57,1%
1	174	29,3	R$ 4.733	2,9%
2	81	42,6	R$ 10.178	85,2%
Cluster 1 reúne os clientes mais jovens e quase não paga (2,9%).
Cluster 2 tem a maior renda e a maior taxa de pagamento (85,2%).
Cluster 0 é mais velho, com renda semelhante à do cluster 1, mas paga bem mais, o que indica que a idade pesa na propensão ao pagamento.
Tecnologias

Python, pandas, NumPy, matplotlib e scikit-learn.
