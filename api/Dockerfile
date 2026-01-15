FROM python:3.13-slim

LABEL maintainer="Votre Nom <votre@email.com>"

RUN apt update -y && apt install -y \
    python-dev \
    python3-dev \
    libsasl2-dev \
    libldap2-dev \
    libssl-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /

COPY requirements.txt /requirements.txt
RUN pip3 install --no-cache-dir -r /requirements.txt

COPY student_age.py /
RUN mkdir /data

VOLUME ["/data"]

EXPOSE 5000

CMD ["python3", "./student_age.py"]

