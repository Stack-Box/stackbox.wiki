## MySQL

1. Find the container id for mysql
`docker ps`

2. Exec into container
`docker exec -it <mysql-container-id> bash`

3. Access database
`mysql -u root -p`
Enter root on password prompt

From here all tables and databases can be accessed

## MongoDB