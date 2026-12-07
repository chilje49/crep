#include "raylib.h"
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define BOARD_COLS 10
#define BOARD_ROWS 20
#define CELL_SIZE  30

#define BOARD_OFFSET_X 40
#define BOARD_OFFSET_Y 50

#define SCREEN_WIDTH  620
#define SCREEN_HEIGHT 700

typedef enum {
    PIECE_NONE = 0,
    PIECE_I,
    PIECE_O,
    PIECE_T,
    PIECE_S,
    PIECE_Z,
    PIECE_J,
    PIECE_L
} PieceType;

typedef struct {
    PieceType type;
    int rot; // 0, 1, 2, 3
    int x;   // 보드 기준 좌측 좌표
    int y;   // 보드 기준 상단 좌표
} Tetromino;

// 4x4 회전 패턴 정의 [종류 0..6][회전 0..3][행 0..3][열 0..3]
static const int SHAPES[7][4][4][4] = {
    // I
    {
        {
            {0,0,0,0},
            {1,1,1,1},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,0,1,0},
            {0,0,1,0},
            {0,0,1,0},
            {0,0,1,0}
        },
        {
            {0,0,0,0},
            {0,0,0,0},
            {1,1,1,1},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,0,0},
            {0,1,0,0},
            {0,1,0,0}
        }
    },
    // O
    {
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        }
    },
    // T
    {
        {
            {0,1,0,0},
            {1,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,1,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,1,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {1,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        }
    },
    // S
    {
        {
            {0,1,1,0},
            {1,1,0,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,1,0},
            {0,0,1,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {0,1,1,0},
            {1,1,0,0},
            {0,0,0,0}
        },
        {
            {1,0,0,0},
            {1,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        }
    },
    // Z
    {
        {
            {1,1,0,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,0,1,0},
            {0,1,1,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,0,0},
            {0,1,1,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {1,1,0,0},
            {1,0,0,0},
            {0,0,0,0}
        }
    },
    // J
    {
        {
            {1,0,0,0},
            {1,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,1,0},
            {0,0,1,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,0,0},
            {1,1,0,0},
            {0,0,0,0}
        }
    },
    // L
    {
        {
            {0,0,1,0},
            {1,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,0,0},
            {0,1,1,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,1,0},
            {1,0,0,0},
            {0,0,0,0}
        },
        {
            {1,1,0,0},
            {0,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        }
    }
};

static Color GetPieceColor(PieceType type) {
    switch (type) {
    case PIECE_I: return (Color) { 0, 220, 235, 255 };   // 시안
    case PIECE_O: return (Color) { 245, 215, 35, 255 };   // 노랑
    case PIECE_T: return (Color) { 165, 65, 225, 255 };   // 보라
    case PIECE_S: return (Color) { 45, 205, 95, 255 };    // 초록
    case PIECE_Z: return (Color) { 235, 60, 75, 255 };    // 빨강
    case PIECE_J: return (Color) { 45, 115, 240, 255 };   // 파랑
    case PIECE_L: return (Color) { 245, 135, 25, 255 };   // 주황
    default:      return BLANK;
    }
}

static bool CanPlace(int board[BOARD_ROWS][BOARD_COLS], PieceType type, int rot, int gx, int gy) {
    int idx = (int)type - 1;
    for (int r = 0; r < 4; r++) {
        for (int c = 0; c < 4; c++) {
            if (!SHAPES[idx][rot][r][c]) continue;

            int bx = gx + c;
            int by = gy + r;

            if (bx < 0 || bx >= BOARD_COLS || by >= BOARD_ROWS) return false;
            if (by >= 0 && board[by][bx] != PIECE_NONE) return false;
        }
    }
    return true;
}

static void LockPiece(int board[BOARD_ROWS][BOARD_COLS], Tetromino p) {
    int idx = (int)p.type - 1;
    for (int r = 0; r < 4; r++) {
        for (int c = 0; c < 4; c++) {
            if (!SHAPES[idx][p.rot][r][c]) continue;
            int bx = p.x + c;
            int by = p.y + r;
            if (by >= 0 && by < BOARD_ROWS && bx >= 0 && bx < BOARD_COLS) {
                board[by][bx] = (int)p.type;
            }
        }
    }
}

static int ClearLines(int board[BOARD_ROWS][BOARD_COLS]) {
    int cleared = 0;
    for (int r = BOARD_ROWS - 1; r >= 0; r--) {
        bool full = true;
        for (int c = 0; c < BOARD_COLS; c++) {
            if (board[r][c] == PIECE_NONE) {
                full = false;
                break;
            }
        }
        if (full) {
            cleared++;
            for (int row = r; row > 0; row--) {
                for (int c = 0; c < BOARD_COLS; c++) {
                    board[row][c] = board[row - 1][c];
                }
            }
            for (int c = 0; c < BOARD_COLS; c++) {
                board[0][c] = PIECE_NONE;
            }
            r++; // 내려온 줄도 다시 검사
        }
    }
    return cleared;
}

static PieceType RandomPieceType(void) {
    return (PieceType)(GetRandomValue(1, 7));
}

static void DrawCell(int px, int py, int size, Color color, bool isGhost) {
    Rectangle rect = { (float)px, (float)py, (float)size, (float)size };
    if (isGhost) {
        DrawRectangleLinesEx(rect, 2.0f, Fade(color, 0.45f));
        DrawRectangle(px + 4, py + 4, size - 8, size - 8, Fade(color, 0.12f));
        return;
    }
    DrawRectangleRec(rect, color);
    DrawRectangle(px + 2, py + 2, size - 4, 5, Fade(WHITE, 0.35f));
    DrawRectangleLinesEx(rect, 1.5f, Fade(BLACK, 0.35f));
}

static void DrawMiniPiece(PieceType type, int offsetX, int offsetY, int cellSize) {
    if (type == PIECE_NONE) return;
    int idx = (int)type - 1;
    Color col = GetPieceColor(type);

    int minR = 4, maxR = -1, minC = 4, maxC = -1;
    for (int r = 0; r < 4; r++) {
        for (int c = 0; c < 4; c++) {
            if (SHAPES[idx][0][r][c]) {
                if (r < minR) minR = r;
                if (r > maxR) maxR = r;
                if (c < minC) minC = c;
                if (c > maxC) maxC = c;
            }
        }
    }
    int w = (maxC - minC + 1) * cellSize;
    int h = (maxR - minR + 1) * cellSize;
    int startX = offsetX - w / 2;
    int startY = offsetY - h / 2;

    for (int r = minR; r <= maxR; r++) {
        for (int c = minC; c <= maxC; c++) {
            if (SHAPES[idx][0][r][c]) {
                DrawCell(startX + (c - minC) * cellSize, startY + (r - minR) * cellSize, cellSize, col, false);
            }
        }
    }
}

static void ResetGame(int board[BOARD_ROWS][BOARD_COLS], Tetromino* cur, PieceType* nextType,
    int* score, int* lines, int* level, float* dropTimer,
    bool* gameOver, bool* paused) {
    memset(board, 0, sizeof(int) * BOARD_ROWS * BOARD_COLS);
    *score = 0;
    *lines = 0;
    *level = 1;
    *dropTimer = 0.0f;
    *gameOver = false;
    *paused = false;

    *nextType = RandomPieceType();
    cur->type = RandomPieceType();
    cur->rot = 0;
    cur->x = BOARD_COLS / 2 - 2;
    cur->y = -1;
}

int main(void) {
    InitWindow(SCREEN_WIDTH, SCREEN_HEIGHT, "Raylib - Tetris");
    SetTargetFPS(60);
    SetRandomSeed((unsigned int)time(NULL));

    int board[BOARD_ROWS][BOARD_COLS];
    Tetromino cur = { 0 };
    PieceType nextType = PIECE_NONE;

    int score = 0;
    int lines = 0;
    int level = 1;
    float dropTimer = 0.0f;
    bool gameOver = false;
    bool paused = false;

    ResetGame(board, &cur, &nextType, &score, &lines, &level, &dropTimer, &gameOver, &paused);

    while (!WindowShouldClose()) {
        float dt = GetFrameTime();

        if (IsKeyPressed(KEY_R)) {
            ResetGame(board, &cur, &nextType, &score, &lines, &level, &dropTimer, &gameOver, &paused);
        }

        if (!gameOver && IsKeyPressed(KEY_P)) {
            paused = !paused;
        }

        if (!gameOver && !paused) {
            // 좌우 이동
            if (IsKeyPressed(KEY_LEFT) || IsKeyPressed(KEY_A)) {
                if (CanPlace(board, cur.type, cur.rot, cur.x - 1, cur.y)) cur.x--;
            }
            if (IsKeyPressed(KEY_RIGHT) || IsKeyPressed(KEY_D)) {
                if (CanPlace(board, cur.type, cur.rot, cur.x + 1, cur.y)) cur.x++;
            }

            // 회전 (벽 차기 오프셋 적용)
            if (IsKeyPressed(KEY_UP) || IsKeyPressed(KEY_W) || IsKeyPressed(KEY_X)) {
                int nextRot = (cur.rot + 1) % 4;
                int kicks[5] = { 0, -1, 1, -2, 2 };
                for (int i = 0; i < 5; i++) {
                    if (CanPlace(board, cur.type, nextRot, cur.x + kicks[i], cur.y)) {
                        cur.rot = nextRot;
                        cur.x += kicks[i];
                        break;
                    }
                }
            }

            // 하드 드롭 (스페이스바)
            if (IsKeyPressed(KEY_SPACE)) {
                int dropDist = 0;
                while (CanPlace(board, cur.type, cur.rot, cur.x, cur.y + 1)) {
                    cur.y++;
                    dropDist++;
                }
                score += dropDist * 2;
                LockPiece(board, cur);

                int cleared = ClearLines(board);
                if (cleared > 0) {
                    const int linePoints[5] = { 0, 100, 300, 500, 800 };
                    score += linePoints[cleared] * level;
                    lines += cleared;
                    level = 1 + (lines / 10);
                }

                cur.type = nextType;
                cur.rot = 0;
                cur.x = BOARD_COLS / 2 - 2;
                cur.y = -1;
                nextType = RandomPieceType();
                dropTimer = 0.0f;

                if (!CanPlace(board, cur.type, cur.rot, cur.x, cur.y)) {
                    gameOver = true;
                }
            }
            else {
                // 낙하 속도 계산 (레벨이 오를수록 빨라짐)
                float fallInterval = 0.75f - (level - 1) * 0.06f;
                if (fallInterval < 0.08f) fallInterval = 0.08f;

                bool softDrop = IsKeyDown(KEY_DOWN) || IsKeyDown(KEY_S);
                if (softDrop) fallInterval *= 0.12f;

                dropTimer += dt;
                if (dropTimer >= fallInterval) {
                    dropTimer = 0.0f;
                    if (CanPlace(board, cur.type, cur.rot, cur.x, cur.y + 1)) {
                        cur.y++;
                        if (softDrop) score += 1;
                    }
                    else {
                        LockPiece(board, cur);

                        int cleared = ClearLines(board);
                        if (cleared > 0) {
                            const int linePoints[5] = { 0, 100, 300, 500, 800 };
                            score += linePoints[cleared] * level;
                            lines += cleared;
                            level = 1 + (lines / 10);
                        }

                        cur.type = nextType;
                        cur.rot = 0;
                        cur.x = BOARD_COLS / 2 - 2;
                        cur.y = -1;
                        nextType = RandomPieceType();

                        if (!CanPlace(board, cur.type, cur.rot, cur.x, cur.y)) {
                            gameOver = true;
                        }
                    }
                }
            }
        }

        // --- 그리기 ---
        BeginDrawing();
        ClearBackground((Color) { 16, 19, 28, 255 });

        int boardW = BOARD_COLS * CELL_SIZE;
        int boardH = BOARD_ROWS * CELL_SIZE;

        // 보드 배경 및 격자
        DrawRectangle(BOARD_OFFSET_X, BOARD_OFFSET_Y, boardW, boardH, (Color) { 26, 30, 44, 255 });
        for (int r = 0; r <= BOARD_ROWS; r++) {
            DrawLine(BOARD_OFFSET_X, BOARD_OFFSET_Y + r * CELL_SIZE,
                BOARD_OFFSET_X + boardW, BOARD_OFFSET_Y + r * CELL_SIZE,
                Fade(RAYWHITE, 0.06f));
        }
        for (int c = 0; c <= BOARD_COLS; c++) {
            DrawLine(BOARD_OFFSET_X + c * CELL_SIZE, BOARD_OFFSET_Y,
                BOARD_OFFSET_X + c * CELL_SIZE, BOARD_OFFSET_Y + boardH,
                Fade(RAYWHITE, 0.06f));
        }
        DrawRectangleLinesEx((Rectangle) { BOARD_OFFSET_X - 2, BOARD_OFFSET_Y - 2, boardW + 4, boardH + 4 },
            2.0f, (Color) { 110, 130, 180, 255 });

        // 고정된 블록 그리기
        for (int r = 0; r < BOARD_ROWS; r++) {
            for (int c = 0; c < BOARD_COLS; c++) {
                if (board[r][c] != PIECE_NONE) {
                    DrawCell(BOARD_OFFSET_X + c * CELL_SIZE,
                        BOARD_OFFSET_Y + r * CELL_SIZE,
                        CELL_SIZE, GetPieceColor((PieceType)board[r][c]), false);
                }
            }
        }

        // 고스트 피스 & 현재 블록 그리기
        if (!gameOver && cur.type != PIECE_NONE) {
            int ghostY = cur.y;
            while (CanPlace(board, cur.type, cur.rot, cur.x, ghostY + 1)) {
                ghostY++;
            }

            int idx = (int)cur.type - 1;
            Color curColor = GetPieceColor(cur.type);

            for (int r = 0; r < 4; r++) {
                for (int c = 0; c < 4; c++) {
                    if (!SHAPES[idx][cur.rot][r][c]) continue;

                    int gy = ghostY + r;
                    int gx = cur.x + c;
                    if (gy >= 0 && gy < BOARD_ROWS && gx >= 0 && gx < BOARD_COLS) {
                        DrawCell(BOARD_OFFSET_X + gx * CELL_SIZE,
                            BOARD_OFFSET_Y + gy * CELL_SIZE,
                            CELL_SIZE, curColor, true);
                    }

                    int py = cur.y + r;
                    int px = cur.x + c;
                    if (py >= 0 && py < BOARD_ROWS && px >= 0 && px < BOARD_COLS) {
                        DrawCell(BOARD_OFFSET_X + px * CELL_SIZE,
                            BOARD_OFFSET_Y + py * CELL_SIZE,
                            CELL_SIZE, curColor, false);
                    }
                }
            }
        }

        // 우측 정보 패널
        int panelX = BOARD_OFFSET_X + boardW + 35;
        DrawText("TETRIS", panelX, BOARD_OFFSET_Y, 34, RAYWHITE);

        // 다음 블록 박스
        DrawRectangle(panelX, BOARD_OFFSET_Y + 55, 190, 120, (Color) { 26, 30, 44, 255 });
        DrawRectangleLinesEx((Rectangle) { panelX, BOARD_OFFSET_Y + 55, 190, 120 }, 1.5f, (Color) { 90, 105, 145, 255 });
        DrawText("NEXT", panelX + 14, BOARD_OFFSET_Y + 65, 18, LIGHTGRAY);
        DrawMiniPiece(nextType, panelX + 95, BOARD_OFFSET_Y + 122, 24);

        // 점수 / 줄 / 레벨
        int statY = BOARD_OFFSET_Y + 205;
        DrawText(TextFormat("SCORE\n%d", score), panelX, statY, 24, RAYWHITE);
        DrawText(TextFormat("LINES\n%d", lines), panelX, statY + 75, 24, (Color) { 120, 220, 255, 255 });
        DrawText(TextFormat("LEVEL\n%d", level), panelX, statY + 150, 24, (Color) { 255, 210, 80, 255 });

        // 조작 안내
        int helpY = BOARD_OFFSET_Y + boardH - 155;
        DrawText("CONTROLS", panelX, helpY, 18, LIGHTGRAY);
        DrawText("A/D or <-/-> : Move", panelX, helpY + 26, 16, GRAY);
        DrawText("W or Up       : Rotate", panelX, helpY + 48, 16, GRAY);
        DrawText("S or Down     : Soft Drop", panelX, helpY + 70, 16, GRAY);
        DrawText("Space         : Hard Drop", panelX, helpY + 92, 16, GRAY);
        DrawText("P / R         : Pause/Reset", panelX, helpY + 114, 16, GRAY);

        // 일시정지 / 게임 오버 오버레이
        if (paused && !gameOver) {
            DrawRectangle(BOARD_OFFSET_X, BOARD_OFFSET_Y, boardW, boardH, Fade(BLACK, 0.65f));
            const char* pText = "PAUSED";
            DrawText(pText, BOARD_OFFSET_X + (boardW - MeasureText(pText, 40)) / 2,
                BOARD_OFFSET_Y + boardH / 2 - 20, 40, RAYWHITE);
        }

        if (gameOver) {
            DrawRectangle(BOARD_OFFSET_X, BOARD_OFFSET_Y, boardW, boardH, Fade(BLACK, 0.72f));
            const char* goText = "GAME OVER";
            const char* reText = "Press [R] to Restart";
            DrawText(goText, BOARD_OFFSET_X + (boardW - MeasureText(goText, 38)) / 2,
                BOARD_OFFSET_Y + boardH / 2 - 36, 38, (Color) { 255, 85, 95, 255 });
            DrawText(reText, BOARD_OFFSET_X + (boardW - MeasureText(reText, 20)) / 2,
                BOARD_OFFSET_Y + boardH / 2 + 14, 20, RAYWHITE);
        }

        EndDrawing();
    }

    CloseWindow();
    return 0;
}
