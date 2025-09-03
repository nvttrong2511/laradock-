#ARG ELK_VERSION
#FROM docker.elastic.co/elasticsearch/elasticsearch:${ELK_VERSION}
#
## CHỈ cài ICU analyzer - đủ tốt cho tiếng Việt
#RUN elasticsearch-plugin install --batch analysis-icu
#
## Thiết lập memory thấp nhất có thể
#USER root
#RUN echo "-Xms256m" >> /usr/share/elasticsearch/config/jvm.options && \
#    echo "-Xmx256m" >> /usr/share/elasticsearch/config/jvm.options
#USER elasticsearch


#ARG ELK_VERSION
#FROM docker.elastic.co/elasticsearch/elasticsearch:8.7.0
#
#RUN elasticsearch-plugin install --batch https://github.com/duydo/elasticsearch-analysis-vietnamese/releases/download/v8.7.0/elasticsearch-analysis-vietnamese-8.7.0.zip
#
#
#USER root
#RUN echo "-Xms512m" >> /usr/share/elasticsearch/config/jvm.options && \
#    echo "-Xmx512m" >> /usr/share/elasticsearch/config/jvm.options
#USER elasticsearch
ARG ELK_VERSION
FROM elasticsearch:${ELK_VERSION}
