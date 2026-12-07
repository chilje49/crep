#include "raylib.h"
#include <math.h>

#define SCREEN_WIDTH  800
#define SCREEN_HEIGHT 600

#define ROWS 7
#define COLS 10
#define BRICK_GAP 4
#define BRICK_OFFSET_TOP 70
#define BRICK_OFFSET_LEFT 22
#define BRICK_HEIGHT 24

typedef struct {
    Rectangle rect;
    Color color;
    int points;
    bool active;
} Brick;

static void InitBricks(Brick bricks[ROWS][COLS], Color rainbow[ROWS]) {
    float totalWidth = SCREEN_WIDTH - (BRICK_OFFSET_LEFT * 2) - (BRICK_GAP * (COLS - 1));
    float brickWidth = totalWidth / COLS;

    for (int r = 0; r < ROWS; r++) {
        for (int c = 0; c < COLS; c++) {
            bricks[r][c].rect = (Rectangle){
                BRICK_OFFSET_LEFT + c * (brickWidth + BRICK_GAP),
                BRICK_OFFSET_TOP + r * (BRICK_HEIGHT + BRICK_GAP),
                brickWidth,
                BRICK_HEIGHT
            };
            bricks[r][c].color = rainbow[r];
            bricks[r][c].points = (ROWS - r) * 10; // 위쪽 줄일수록 고득점 (70~10점)
            bricks[r][c].active = true;
        }
    }
}

static void ResetBall(Vector2* ballPos, Vector2* ballVel, Rectangle paddle, bool* ballLaunched) {
    *ballLaunched = false;
    ballPos->x = paddle.x + paddle.width / 2.0f;
    ballPos->y = paddle.y - 10.0f;
    ballVel->x = 0.0f;
    ballVel->y = 0.0f;
}

int main(void) {
    InitWindow(SCREEN_WIDTH, SCREEN_HEIGHT, "Raylib - Rainbow Breakout");
    SetTargetFPS(60);

    // 무지개 7색 (빨, 주, 노, 초, 파, 남, 보)
    Color rainbow[ROWS] = {
        { 230, 41,  55,  255 }, // Red
        { 255, 130, 0,   255 }, // Orange
        { 253, 224, 30,  255 }, // Yellow
        { 0,   190, 70,  255 }, // Green
        { 0,   121, 241, 255 }, // Blue
        { 55,  50,  160, 255 }, // Indigo
        { 155, 60,  210, 255 }  // Violet
    };

    Brick bricks[ROWS][COLS];
    InitBricks(bricks, rainbow);

    Rectangle paddle = { SCREEN_WIDTH / 2.0f - 60.0f, SCREEN_HEIGHT - 45.0f, 120.0f, 16.0f };
    float paddleSpeed = 520.0f;

    Vector2 ballPos = { 0 };
    Vector2 ballVel = { 0 };
    float ballRadius = 8.0f;
    float ballSpeed = 420.0f;
    bool ballLaunched = false;

    int score = 0;
    int lives = 3;
    int activeBricks = ROWS * COLS;
    bool gameOver = false;
    bool gameWon = false;

    ResetBall(&ballPos, &ballVel, paddle, &ballLaunched);

    while (!WindowShouldClose()) {
        float dt = GetFrameTime();

        // 게임 종료 후 스페이스바로 재시작
        if (gameOver || gameWon) {
            if (IsKeyPressed(KEY_SPACE)) {
                InitBricks(bricks, rainbow);
                paddle.x = SCREEN_WIDTH / 2.0f - paddle.width / 2.0f;
                score = 0;
                lives = 3;
                activeBricks = ROWS * COLS;
                gameOver = false;
                gameWon = false;
                ResetBall(&ballPos, &ballVel, paddle, &ballLaunched);
            }
        }
        else {
            // 1. 패들 이동
            if (IsKeyDown(KEY_LEFT) || IsKeyDown(KEY_A)) paddle.x -= paddleSpeed * dt;
            if (IsKeyDown(KEY_RIGHT) || IsKeyDown(KEY_D)) paddle.x += paddleSpeed * dt;

            if (paddle.x < 0) paddle.x = 0;
            if (paddle.x + paddle.width > SCREEN_WIDTH) paddle.x = SCREEN_WIDTH - paddle.width;

            // 2. 공 발사 대기 상태
            if (!ballLaunched) {
                ballPos.x = paddle.x + paddle.width / 2.0f;
                ballPos.y = paddle.y - ballRadius - 1.0f;

                if (IsKeyPressed(KEY_SPACE)) {
                    ballLaunched = true;
                    float angle = -60.0f * DEG2RAD; // 오른쪽 위 60도 방향으로 발사
                    ballVel.x = cosf(angle) * ballSpeed;
                    ballVel.y = sinf(angle) * ballSpeed;
                }
            }
            else {
                // 3. 공 이동
                ballPos.x += ballVel.x * dt;
                ballPos.y += ballVel.y * dt;

                // 좌우 벽 충돌
                if (ballPos.x - ballRadius <= 0) {
                    ballPos.x = ballRadius;
                    ballVel.x *= -1.0f;
                }
                else if (ballPos.x + ballRadius >= SCREEN_WIDTH) {
                    ballPos.x = SCREEN_WIDTH - ballRadius;
                    ballVel.x *= -1.0f;
                }

                // 천장 충돌
                if (ballPos.y - ballRadius <= 0) {
                    ballPos.y = ballRadius;
                    ballVel.y *= -1.0f;
                }

                // 바닥 추락 처리
                if (ballPos.y - ballRadius > SCREEN_HEIGHT) {
                    lives--;
                    if (lives <= 0) {
                        gameOver = true;
                    }
                    else {
                        ResetBall(&ballPos, &ballVel, paddle, &ballLaunched);
                    }
                }

                // 4. 패들 충돌 (맞은 위치에 따라 반사각 조절)
                if (ballVel.y > 0 && CheckCollisionCircleRec(ballPos, ballRadius, paddle)) {
                    float hitOffset = (ballPos.x - (paddle.x + paddle.width / 2.0f)) / (paddle.width / 2.0f);
                    if (hitOffset < -1.0f) hitOffset = -1.0f;
                    if (hitOffset > 1.0f)  hitOffset = 1.0f;

                    float bounceAngle = hitOffset * (60.0f * DEG2RAD); // 최대 ±60도
                    ballVel.x = sinf(bounceAngle) * ballSpeed;
                    ballVel.y = -cosf(bounceAngle) * ballSpeed;
                    ballPos.y = paddle.y - ballRadius - 1.0f;
                }

                // 5. 벽돌 충돌 검사 (한 프레임에 한 벽돌만 깨지도록 처리)
                bool hitBrick = false;
                for (int r = 0; r < ROWS && !hitBrick; r++) {
                    for (int c = 0; c < COLS && !hitBrick; c++) {
                        if (!bricks[r][c].active) continue;

                        if (CheckCollisionCircleRec(ballPos, ballRadius, bricks[r][c].rect)) {
                            bricks[r][c].active = false;
                            score += bricks[r][c].points;
                            activeBricks--;
                            hitBrick = true;

                            // 벽돌의 어느 면(상하 vs 좌우)에 부딪혔는지 판별
                            Rectangle b = bricks[r][c].rect;
                            float overlapLeft = (ballPos.x + ballRadius) - b.x;
                            float overlapRight = (b.x + b.width) - (ballPos.x - ballRadius);
                            float overlapTop = (ballPos.y + ballRadius) - b.y;
                            float overlapBottom = (b.y + b.height) - (ballPos.y - ballRadius);

                            float minOverlapX = (overlapLeft < overlapRight) ? overlapLeft : overlapRight;
                            float minOverlapY = (overlapTop < overlapBottom) ? overlapTop : overlapBottom;

                            if (minOverlapX < minOverlapY) {
                                ballVel.x *= -1.0f;
                            }
                            else {
                                ballVel.y *= -1.0f;
                            }

                            if (activeBricks <= 0) {
                                gameWon = true;
                            }
                        }
                    }
                }
            }
        }

        // --- 그리기 ---
        BeginDrawing();
        ClearBackground((Color) { 18, 20, 28, 255 });

        // 상단 UI
        DrawText(TextFormat("SCORE: %04d", score), 22, 20, 24, RAYWHITE);
        DrawText(TextFormat("LIVES: %d", lives), SCREEN_WIDTH - 135, 20, 24, (Color) { 255, 90, 95, 255 });

        // 무지개 벽돌 그리기
        for (int r = 0; r < ROWS; r++) {
            for (int c = 0; c < COLS; c++) {
                if (!bricks[r][c].active) continue;
                Rectangle rect = bricks[r][c].rect;
                DrawRectangleRounded(rect, 0.25f, 4, bricks[r][c].color);
                // 상단 하이라이트 라인
                DrawRectangle(rect.x + 4, rect.y + 3, rect.width - 8, 3, Fade(WHITE, 0.35f));
            }
        }

        // 패들 & 공 그리기
        DrawRectangleRounded(paddle, 0.5f, 8, RAYWHITE);
        DrawCircleV(ballPos, ballRadius, (Color) { 255, 245, 180, 255 });

        // 안내 메시지
        if (!ballLaunched && !gameOver && !gameWon) {
            const char* msg = "PRESS [SPACE] TO LAUNCH  |  MOVE: A/D or ARROWS";
            int textW = MeasureText(msg, 20);
            DrawText(msg, (SCREEN_WIDTH - textW) / 2, SCREEN_HEIGHT / 2 + 60, 20, LIGHTGRAY);
        }

        if (gameOver) {
            DrawRectangle(0, 0, SCREEN_WIDTH, SCREEN_HEIGHT, Fade(BLACK, 0.65f));
            const char* title = "GAME OVER";
            const char* sub = "Press [SPACE] to Play Again";
            DrawText(title, (SCREEN_WIDTH - MeasureText(title, 50)) / 2, SCREEN_HEIGHT / 2 - 40, 50, RED);
            DrawText(sub, (SCREEN_WIDTH - MeasureText(sub, 22)) / 2, SCREEN_HEIGHT / 2 + 25, 22, RAYWHITE);
        }
        else if (gameWon) {
            DrawRectangle(0, 0, SCREEN_WIDTH, SCREEN_HEIGHT, Fade(BLACK, 0.65f));
            const char* title = "RAINBOW CLEARED!";
            const char* sub = TextFormat("Final Score: %d  -  Press [SPACE] to Restart", score);
            DrawText(title, (SCREEN_WIDTH - MeasureText(title, 46)) / 2, SCREEN_HEIGHT / 2 - 40, 46, GOLD);
            DrawText(sub, (SCREEN_WIDTH - MeasureText(sub, 22)) / 2, SCREEN_HEIGHT / 2 + 25, 22, RAYWHITE);
        }

        EndDrawing();
    }

    CloseWindow();
    return 0;
}
