```C++
#include<stdio.h>
struct Point
{
    float x;
    float y;
};
float SlopePoint(Point p1, Point p2)
{
    return (p2.y - p1.y) / (p2.x - p1.x);
    
}
float numberPoint(Point p1, Point p2)
{
    return p1.y - (p2.y - p1.y) / (p2.x - p1.x) * p1.x;
}

void LinePoint(float a, float b, float c, float d)
{
    Point temp = { 0,0 };
    temp.x = (d - c) / (a - b);
    temp.y = a * (d - c) / (a - b) + c;

    printf("(%f, %f)\n", temp.x, temp.y);
}

int main()
{
    Point a1 = { 0,3 };
    Point a2 = { 3,0 };
    Point b1 = { 0,2 };
    Point b2 = { 2,1 };
    SlopePoint(a1, a2);
    SlopePoint(b1, b2);
    float a = SlopePoint(a1, a2);
    float b = SlopePoint(b1, b2);
    float c = numberPoint(a1, a2);
    float d = numberPoint(b1, b2);

    LinePoint(a, b, c, d);
}
