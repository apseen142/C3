# C3
The program two numbers 
#include<stdio.h>
#define max 100
struct queue {
    int arr[max];
    int front;
    int rear;
};
int isempty(struct queue *q) {
    return q->front==-1||q->front>q->rear;
}
int dequeue(struct queue *q) {
    if(isempty(q)) {
        printf("Queue is empty....");
        return-1;
    }
    int value=q->arr[q->front++];
    printf("%d dequeue...\n",value);
    if(q->front > q->rear) {
        q->front=q->rear=-1;
    }
    return value;
    }
    int main() {
        struct queue q;
        q.front=q.rear=-1;
        q.arr[0]=75;
        q.arr[1]=57;
        q.front=0; q.rear=1;
        dequeue(&q);
        dequeue(&q);
        dequeue(&q);
        return 0;
    }
    
