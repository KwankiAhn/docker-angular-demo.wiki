## build docker image
sudo docker build --tag=ahnkwanki/demo:0.1 .
## run as container
sudo docker run -d --rm --name demo -p 4200:4200 ahnkwanki/demo:0.1