DOCKER_COMPOSE = srcs/docker-compose.yml
DATA_PATH = /home/aylamiri/data

all:
	@mkdir -p $(DATA_PATH)/wordpress
	@mkdir -p $(DATA_PATH)/mariadb 
	docker compose -f $(DOCKER_COMPOSE) up --build -d

down:
	docker compose -f $(DOCKER_COMPOSE) down

clean:
	docker compose -f $(DOCKER_COMPOSE) down --volumes --remove-orphans

fclean: clean
	docker system prune -a --volumes -f
	@sudo rm -rf $(DATA_PATH)/*

re: fclean all

.PHONY: all down clean fclean re