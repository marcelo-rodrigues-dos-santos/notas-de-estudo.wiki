## Sistemas de Informações Geográficas (SIG)

- **Geoinformação**
   - **Representação**
      - Modelo de raster: matricial
      - Vetorial: pontos, linhas e polígonos
   - **Padrões**
      - FGDC: comitê dos EUA responsável por coordenar o desenvolvimento de padrões e políticas para dados geoespaciais no governo federal
      - Série ISO 191xx: conjunto de normas internacionais desenvolvidas pela ISO/TC 211, voltadas para a padronização de informações geográficas
- **Localização Espacial**
   - **Sistema de Coordenadas Geográficas**
      - Latitude (ϕ): Equador 90° sul e 90° norte
      - Longitude (λ): Greenwich 180° oeste e 180° leste
   - **Sistemas de Referência Geodésicos**
      - WGS84 (*World Geodetic System 1984*)
      - SIRGAS2000 (Sistema de Referência Geocêntrico para as Américas)
   - **Superfícies de Projeção Cartográfica**
      - Cilíndrica: regiões equatoriais
      - Cônica: médias latitudes
      - Plana/azimutal: áreas polares
   - **Propriedades das projeções**
      - Conformidade
      - Equivalência
      - Equidistância
      - Azimutabilidade
- **Arquitetura Básica** (Cliente-Servidor)
   - Camada de Apresentação
   - Camada de Lógica
   - Camada de Dados

![Métricas BD](/marcelo-d3v/documentation/blob/main/imgs/SIG_arquitetura.png)