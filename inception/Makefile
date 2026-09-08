NAME = inception
COMPOSE_FILE = srcs/docker-compose.yml
VOLUMES_PATH = /home/aylamiri/data

all : up

up : 
	@mkdir -p $(VOLUMES_PATH)/mariadb_data
	@mkdir -p $(VOLUMES_PATH)/wordpress_data
	@docker compose -f $(COMPOSE_FILE) up --build -d
	
down :
	@docker compose -f $(COMPOSE_FILE) down

clean :
	@docker compose -f $(COMPOSE_FILE) down --volumes

fclean : clean
	@docker compose -f $(COMPOSE_FILE) down --rmi all
	@sudo rm -rf $(VOLUMES_PATH)

re : fclean all

.PHONY: all down clean fclean re up