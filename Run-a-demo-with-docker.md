
Start a dummy Postgres container

'''
docker run --name dummy_db -e POSTGRES_PASSWORD=plop -d postgres
'''

Launch the PG dashboard demo container 

'''
docker run --name pgdashboard_demo -p 3030:3030 --link dummy_db:postgres -d postgresql-dashboard-demo
'''


go to http://127.0.0.1:3030

