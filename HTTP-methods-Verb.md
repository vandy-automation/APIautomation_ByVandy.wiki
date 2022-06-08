Get: used to search and fetch data.
Put: used updated existing resource
post: used create new resource
delete: used to delete resource


put and delete are idempotent means, how many times performed the result will always be same.
Post and put are almost same but have difference in their result/response, Post may have changed result like create new resource but Put is idempotent.