#ychat service
session layer send msg to ychat service. and ychat send the msg to redis-queue.
another ychat service notify has msg,and pull msg from redis-queue,and push the msg to session lay.
session lay push msg to client.
client ack_msg to sessio lay,session lay forward the ack_msg to ychat. ychat receivce the ack_msg, and update the msg‘status in mongodb. 
