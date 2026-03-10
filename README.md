#include <stdio.h> #include
<string.h>
int main()
{
int n,i,j,time=0,completed=0;
char pid[20][10];
int at[20],bt[20],pr[20];
int wt[20],tat[20],ct[20];
int done[20]={0};
float avg_wt=0,avg_tat=0;
scanf("%d"
,&n);
for(i=0;i<n;i++)
{
scanf("%s %d %d
%d"
,pid[i],&at[i],&bt[i],&pr[i]);
}
while(completed<n)
{
int idx=-1;
int highest=9999;
for(i=0;i<n;i++)
{
if(at[i]<=time && done[i]==0)
{
if(pr[i]<highest)
{
highest=pr[i];
idx=i;
}
}
}
