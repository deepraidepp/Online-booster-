class public Lalienkrishn/moderndialog/a;
.super Ljava/lang/Object;
.source "SourceFile"


# direct methods
.method private static a(ILandroid/content/Context;)I
    .registers 4
h
    .prologue
    .line 263
    invoke-virtual {p1}, Landroid/content/Context;ú->getResources()Landroid/content/res/Resources;

    move-result-object v0

    invoke-virtual {v0}, Landroid/content/res/Resources;->getDisplayMetrics()Landroid/util/DisplayMetrics;

    move-result-object v0

    iget v0, v0, Landroid/util/DisplayMetrics;->density:F

    .line 264
    int-to-float v1, p0

    mul-float/2addr v0, v1

    invoke-static {v0}, Ljava/lang/Math;->round(F)I

    move-result v0

    return v0
.end method

.method private static a(Landroid/graphics/Bitmap;I)Landroid/graphics/Bitmap;
    .registers 9

    .prologue
    const/4 v6, 0x0

    .line 244
    invoke-virtual {p0}, Landroid/graphics/Bitmap;->getWidth()I

    move-result v0

    invoke-virtual {p0}, Landroid/graphics/Bitmap;->getHeight()I

    move-result v1

    sget-object v2, Landroid/graphics/Bitmap$Config;->ARGB_8888:Landroid/graphics/Bitmap$Config;

    invoke-static {v0, v1, v2}, Landroid/graphics/Bitmap;->createBitmap(IILandroid/graphics/Bitmap$Config;)Landroid/graphics/Bitmap;

    move-result-object v0

    .line 245
    new-instance v1, Landroid/graphics/Canvas;

    invoke-direct {v1, v0}, Landroid/graphics/Canvas;-><init>(Landroid/graphics/Bitmap;)V

    .line 247
    new-instance v2, Landroid/graphics/Paint;

    invoke-direct {v2}, Landroid/graphics/Paint;-><init>()V

    .line 248
    new-instance v3, Landroid/graphics/Rect;

    invoke-virtual {p0}, Landroid/graphics/Bitmap;->getWidth()I

    move-result v4

    invoke-virtual {p0}, Landroid/graphics/Bitmap;->getHeight()I

    move-result v5

    invoke-direct {v3, v6, v6, v4, v5}, Landroid/graphics/Rect;-><init>(IIII)V

    .line 249
    new-instance v4, Landroid/graphics/RectF;

    invoke-direct {v4, v3}, Landroid/graphics/RectF;-><init>(Landroid/graphics/Rect;)V

    .line 251
    const/4 v5, 0x1

    invoke-virtual {v2, v5}, Landroid/graphics/Paint;->setAntiAlias(Z)V

    .line 252
    invoke-virtual {v1, v6, v6, v6, v6}, Landroid/graphics/Canvas;->drawARGB(IIII)V

    .line 253
    const/4 v5, -0x1

    invoke-virtual {v2, v5}, Landroid/graphics/Paint;->setColor(I)V

    .line 254
    int-to-float v5, p1

    int-to-float v6, p1

    invoke-virtual {v1, v4, v5, v6, v2}, Landroid/graphics/Canvas;->drawRoundRect(Landroid/graphics/RectF;FFLandroid/graphics/Paint;)V

    .line 256
    new-instance v4, Landroid/graphics/PorterDuffXfermode;

    sget-object v5, Landroid/graphics/PorterDuff$Mode;->SRC_IN:Landroid/graphics/PorterDuff$Mode;

    invoke-direct {v4, v5}, Landroid/graphics/PorterDuffXfermode;-><init>(Landroid/graphics/PorterDuff$Mode;)V

    invoke-virtual {v2, v4}, Landroid/graphics/Paint;->setXfermode(Landroid/graphics/Xfermode;)Landroid/graphics/Xfermode;

    .line 257
    invoke-virtual {v1, p0, v3, v3, v2}, Landroid/graphics/Canvas;->drawBitmap(Landroid/graphics/Bitmap;Landroid/graphics/Rect;Landroid/graphics/Rect;Landroid/graphics/Paint;)V

    .line 259
    return-object v0
.end method

.method public static a(Landroid/app/Activity;)V
    .registers 16

    .prologue
    const/16 v14, 0xa

    const/16 v13, 0x14

    const/16 v10, 0xc

    const/4 v11, 0x1

    const/4 v12, 0x0

    .line 40
    const-string v0, "DialogPrefs"

    invoke-virtual {p0, v0, v12}, Landroid/content/ContextWrapper;->getSharedPreferences(Ljava/lang/String;I)Landroid/content/SharedPreferences;

    move-result-object v1

    .line 41
    const-string v0, "dont_show_again"

    invoke-interface {v1, v0, v12}, Landroid/content/SharedPreferences;->getBoolean(Ljava/lang/String;Z)Z

    move-result v0

    if-eqz v0, :cond_17

    .line 229
    :goto_16
    return-void

    .line 45
    :cond_17
    new-instance v2, Landroid/app/Dialog;

    invoke-direct {v2, p0}, Landroid/app/Dialog;-><init>(Landroid/content/Context;)V

    .line 46
    invoke-virtual {v2, v11}, Landroid/app/Dialog;->requestWindowFeature(I)Z

    .line 47
    invoke-virtual {v2, v12}, Landroid/app/Dialog;->setCancelable(Z)V

    .line 50
    new-instance v3, Landroid/widget/LinearLayout;

    invoke-direct {v3, p0}, Landroid/widget/LinearLayout;-><init>(Landroid/content/Context;)V

    .line 51
    invoke-virtual {v3, v11}, Landroid/widget/LinearLayout;->setOrientation(I)V

    .line 52
    invoke-static {v13, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v0

    .line 53
    invoke-virtual {v3, v0, v0, v0, v0}, Landroid/view/View;->setPadding(IIII)V

    .line 56
    new-instance v0, Landroid/graphics/drawable/GradientDrawable;

    invoke-direct {v0}, Landroid/graphics/drawable/GradientDrawable;-><init>()V

    .line 57
    invoke-virtual {v0, v12}, Landroid/graphics/drawable/GradientDrawable;->setShape(I)V

    .line 58
    const/16 v4, 0xf

    invoke-static {v4, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v4

    int-to-float v4, v4

    invoke-virtual {v0, v4}, Landroid/graphics/drawable/GradientDrawable;->setCornerRadius(F)V

    .line 59
    const-string v4, "#2A2438"

    invoke-static {v4}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v4

    invoke-virtual {v0, v4}, Landroid/graphics/drawable/GradientDrawable;->setColor(I)V

    .line 60
    const/4 v4, 0x2

    invoke-static {v4, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v4

    const-string v5, "#6C4DF6"

    invoke-static {v5}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v5

    invoke-virtual {v0, v4, v5}, Landroid/graphics/drawable/GradientDrawable;->setStroke(II)V

    .line 61
    invoke-virtual {v3, v0}, Landroid/view/View;->setBackground(Landroid/graphics/drawable/Drawable;)V

    .line 64
    new-instance v4, Landroid/widget/LinearLayout;

    invoke-direct {v4, p0}, Landroid/widget/LinearLayout;-><init>(Landroid/content/Context;)V

    .line 65
    invoke-virtual {v4, v12}, Landroid/widget/LinearLayout;->setOrientation(I)V

    .line 66
    const/16 v0, 0x10

    invoke-virtual {v4, v0}, Landroid/widget/LinearLayout;->setGravity(I)V

    .line 67
    const/16 v0, 0xf

    invoke-static {v0, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v0

    invoke-virtual {v4, v12, v12, v12, v0}, Landroid/view/View;->setPadding(IIII)V

    .line 70
    new-instance v5, Landroid/widget/ImageView;

    invoke-direct {v5, p0}, Landroid/widget/ImageView;-><init>(Landroid/content/Context;)V

    .line 72
    :try_start_78
    invoke-virtual {p0}, Landroid/view/ContextThemeWrapper;->getAssets()Landroid/content/res/AssetManager;

    move-result-object v0

    const-string v6, "logo.png"

    invoke-virtual {v0, v6}, Landroid/content/res/AssetManager;->open(Ljava/lang/String;)Ljava/io/InputStream;

    move-result-object v0

    .line 73
    invoke-static {v0}, Landroid/graphics/BitmapFactory;->decodeStream(Ljava/io/InputStream;)Landroid/graphics/Bitmap;

    move-result-object v6

    .line 74
    const/16 v7, 0x14

    invoke-static {v7, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v7

    invoke-static {v6, v7}, Lalienkrishn/moderndialog/a;->a(Landroid/graphics/Bitmap;I)Landroid/graphics/Bitmap;

    move-result-object v6

    invoke-virtual {v5, v6}, Landroid/widget/ImageView;->setImageBitmap(Landroid/graphics/Bitmap;)V

    .line 75
    invoke-virtual {v0}, Ljava/io/InputStream;->close()V

    .line 77
    new-instance v0, Landroid/graphics/drawable/GradientDrawable;

    invoke-direct {v0}, Landroid/graphics/drawable/GradientDrawable;-><init>()V

    .line 78
    const/4 v6, 0x1

    invoke-virtual {v0, v6}, Landroid/graphics/drawable/GradientDrawable;->setShape(I)V

    .line 79
    const/4 v6, 0x0

    invoke-virtual {v0, v6}, Landroid/graphics/drawable/GradientDrawable;->setColor(I)V

    .line 80
    const/4 v6, 0x2

    invoke-static {v6, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v6

    const-string v7, "#6C4DF6"

    invoke-static {v7}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v7

    invoke-virtual {v0, v6, v7}, Landroid/graphics/drawable/GradientDrawable;->setStroke(II)V

    .line 81
    invoke-virtual {v5, v0}, Landroid/view/View;->setBackground(Landroid/graphics/drawable/Drawable;)V
    :try_end_b4
    .catch Ljava/io/IOException; {:try_start_78 .. :try_end_b4} :catch_313

    .line 86
    :goto_b4
    new-instance v0, Landroid/widget/LinearLayout$LayoutParams;

    const/16 v6, 0x3c

    invoke-static {v6, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v6

    const/16 v7, 0x3c

    invoke-static {v7, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v7

    invoke-direct {v0, v6, v7}, Landroid/widget/LinearLayout$LayoutParams;-><init>(II)V

    .line 88
    const/16 v6, 0xf

    invoke-static {v6, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v6

    invoke-virtual {v0, v12, v12, v6, v12}, Landroid/view/ViewGroup$MarginLayoutParams;->setMargins(IIII)V

    .line 89
    invoke-virtual {v5, v0}, Landroid/view/View;->setLayoutParams(Landroid/view/ViewGroup$LayoutParams;)V

    .line 92
    new-instance v6, Landroid/widget/TextView;

    invoke-direct {v6, p0}, Landroid/widget/TextView;-><init>(Landroid/content/Context;)V

    .line 93
    const-string v0, "\ud83c\udde6\ud83c\uddea\ud83c\udde9\u200ce͞e͞p͞\ud83d\udd25"

    invoke-virtual {v6, v0}, Landroid/widget/TextView;->setText(Ljava/lang/CharSequence;)V

    .line 94
    int-to-float v0, v13

    invoke-virtual {v6, v0}, Landroid/widget/TextView;->setTextSize(F)V

    .line 95
    const-string v0, "#6C4DF6"

    invoke-static {v0}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v0

    invoke-virtual {v6, v0}, Landroid/widget/TextView;->setTextColor(I)V

    .line 96
    const/4 v0, 0x0

    check-cast v0, Landroid/graphics/Typeface;

    invoke-virtual {v6, v0, v11}, Landroid/widget/TextView;->setTypeface(Landroid/graphics/Typeface;I)V

    .line 98
    new-instance v0, Landroid/graphics/drawable/GradientDrawable;

    invoke-direct {v0}, Landroid/graphics/drawable/GradientDrawable;-><init>()V

    .line 99
    invoke-virtual {v0, v12}, Landroid/graphics/drawable/GradientDrawable;->setShape(I)V

    .line 100
    const/4 v7, 0x6

    invoke-static {v7, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v7

    int-to-float v7, v7

    invoke-virtual {v0, v7}, Landroid/graphics/drawable/GradientDrawable;->setCornerRadius(F)V

    .line 101
    invoke-virtual {v0, v12}, Landroid/graphics/drawable/GradientDrawable;->setColor(I)V

    .line 102
    invoke-static {v11, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v7

    const-string v8, "#6C4DF6"

    invoke-static {v8}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v8

    invoke-virtual {v0, v7, v8}, Landroid/graphics/drawable/GradientDrawable;->setStroke(II)V

    .line 103
    invoke-virtual {v6, v0}, Landroid/view/View;->setBackground(Landroid/graphics/drawable/Drawable;)V

    .line 104
    invoke-static {v10, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v0

    const/4 v7, 0x6

    invoke-static {v7, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v7

    invoke-static {v10, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v8

    const/4 v9, 0x6

    invoke-static {v9, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v9

    invoke-virtual {v6, v0, v7, v8, v9}, Landroid/widget/TextView;->setPadding(IIII)V

    .line 107
    invoke-virtual {v4, v5}, Landroid/view/ViewGroup;->addView(Landroid/view/View;)V

    .line 108
    invoke-virtual {v4, v6}, Landroid/view/ViewGroup;->addView(Landroid/view/View;)V

    .line 111
    new-instance v0, Landroid/widget/TextView;

    invoke-direct {v0, p0}, Landroid/widget/TextView;-><init>(Landroid/content/Context;)V

    .line 112
    const-string v5, "Join our Telegram channel for exclusive mods and updates!"

    invoke-virtual {v0, v5}, Landroid/widget/TextView;->setText(Ljava/lang/CharSequence;)V

    .line 113
    const/16 v5, 0x10

    int-to-float v5, v5

    invoke-virtual {v0, v5}, Landroid/widget/TextView;->setTextSize(F)V

    .line 114
    const-string v5, "#D1D1D1"

    invoke-static {v5}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v5

    invoke-virtual {v0, v5}, Landroid/widget/TextView;->setTextColor(I)V

    .line 115
    invoke-static {v10, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v5

    invoke-static {v10, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v6

    invoke-static {v10, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v7

    invoke-static {v13, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v8

    invoke-virtual {v0, v5, v6, v7, v8}, Landroid/widget/TextView;->setPadding(IIII)V

    .line 118
    new-instance v5, Landroid/graphics/drawable/GradientDrawable;

    invoke-direct {v5}, Landroid/graphics/drawable/GradientDrawable;-><init>()V

    .line 119
    invoke-virtual {v5, v12}, Landroid/graphics/drawable/GradientDrawable;->setShape(I)V

    .line 120
    const/16 v6, 0x8

    invoke-static {v6, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v6

    int-to-float v6, v6

    invoke-virtual {v5, v6}, Landroid/graphics/drawable/GradientDrawable;->setCornerRadius(F)V

    .line 121
    const-string v6, "#3A3545"

    invoke-static {v6}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v6

    invoke-virtual {v5, v6}, Landroid/graphics/drawable/GradientDrawable;->setColor(I)V

    .line 122
    invoke-static {v11, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v6

    const-string v7, "#6C4DF6"

    invoke-static {v7}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v7

    invoke-virtual {v5, v6, v7}, Landroid/graphics/drawable/GradientDrawable;->setStroke(II)V

    .line 123
    invoke-virtual {v0, v5}, Landroid/view/View;->setBackground(Landroid/graphics/drawable/Drawable;)V

    .line 126
    new-instance v5, Landroid/widget/LinearLayout;

    invoke-direct {v5, p0}, Landroid/widget/LinearLayout;-><init>(Landroid/content/Context;)V

    .line 127
    invoke-virtual {v5, v12}, Landroid/widget/LinearLayout;->setOrientation(I)V

    .line 128
    const/16 v6, 0xf

    invoke-static {v6, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v6

    invoke-static {v13, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v7

    invoke-virtual {v5, v12, v6, v12, v7}, Landroid/view/View;->setPadding(IIII)V

    .line 130
    new-instance v6, Landroid/widget/RadioButton;

    invoke-direct {v6, p0}, Landroid/widget/RadioButton;-><init>(Landroid/content/Context;)V

    .line 131
    const-string v7, "Don\'t show this again"

    invoke-virtual {v6, v7}, Landroid/widget/TextView;->setText(Ljava/lang/CharSequence;)V

    .line 132
    const-string v7, "#B3B3B3"

    invoke-static {v7}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v7

    invoke-virtual {v6, v7}, Landroid/widget/TextView;->setTextColor(I)V

    .line 133
    const-string v7, "#6C4DF6"

    invoke-static {v7}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v7

    invoke-static {v7}, Landroid/content/res/ColorStateList;->valueOf(I)Landroid/content/res/ColorStateList;

    move-result-object v7

    invoke-virtual {v6, v7}, Landroid/widget/CompoundButton;->setButtonTintList(Landroid/content/res/ColorStateList;)V

    .line 134
    const/16 v7, 0xe

    int-to-float v7, v7

    invoke-virtual {v6, v7}, Landroid/widget/TextView;->setTextSize(F)V

    .line 137
    const/16 v7, 0x8

    invoke-static {v7, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v7

    invoke-static {v10, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v8

    const/16 v9, 0x8

    invoke-static {v9, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v9

    invoke-static {v10, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v10

    invoke-virtual {v6, v7, v8, v9, v10}, Landroid/widget/TextView;->setPadding(IIII)V

    .line 140
    new-instance v7, Landroid/graphics/drawable/GradientDrawable;

    invoke-direct {v7}, Landroid/graphics/drawable/GradientDrawable;-><init>()V

    .line 141
    invoke-virtual {v7, v12}, Landroid/graphics/drawable/GradientDrawable;->setShape(I)V

    .line 142
    const/16 v8, 0x8

    invoke-static {v8, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v8

    int-to-float v8, v8

    invoke-virtual {v7, v8}, Landroid/graphics/drawable/GradientDrawable;->setCornerRadius(F)V

    .line 143
    invoke-virtual {v7, v12}, Landroid/graphics/drawable/GradientDrawable;->setColor(I)V

    .line 144
    invoke-static {v11, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v8

    const-string v9, "#6C4DF6"

    invoke-static {v9}, Landroid/graphics/Color;->parseColor(Ljava/lang/String;)I

    move-result v9

    invoke-virtual {v7, v8, v9}, Landroid/graphics/drawable/GradientDrawable;->setStroke(II)V

    .line 145
    invoke-virtual {v6, v7}, Landroid/view/View;->setBackground(Landroid/graphics/drawable/Drawable;)V

    .line 147
    invoke-interface {v1}, Landroid/content/SharedPreferences;->edit()Landroid/content/SharedPreferences$Editor;

    move-result-object v1

    .line 148
    new-instance v7, Lalienkrishn/moderndialog/b;

    invoke-direct {v7, v1, v6}, Lalienkrishn/moderndialog/b;-><init>(Landroid/content/SharedPreferences$Editor;Landroid/widget/RadioButton;)V

    invoke-virtual {v6, v7}, Landroid/view/View;->setOnClickListener(Landroid/view/View$OnClickListener;)V

    .line 155
    invoke-virtual {v5, v6}, Landroid/view/ViewGroup;->addView(Landroid/view/View;)V

    .line 158
    new-instance v1, Landroid/widget/LinearLayout;

    invoke-direct {v1, p0}, Landroid/widget/LinearLayout;-><init>(Landroid/content/Context;)V

    .line 159
    invoke-virtual {v1, v12}, Landroid/widget/LinearLayout;->setOrientation(I)V

    .line 160
    const v6, 0x800005

    invoke-virtual {v1, v6}, Landroid/widget/LinearLayout;->setGravity(I)V

    .line 161
    invoke-static {v14, p0}, Lalienkrishn/moderndialog/a;->a(ILandroid/content/Context;)I

    move-result v6

    invoke-virtual {v1, v12, v6, v12, v12}, Landroid/view/View;->setPadding(IIII)V

    .line 164
    new-instance v6, Landroid/widget/Button;

    invoke-direct {v6, p0}, Landroid/widget/Button;-><init>(Landroid/content/Context;)V

    .line 165
    const-string v7, "OK"

    invoke-virtual {v6, v7}, Landroid/widget/TextView;->setText(Ljava/lang/CharSequence;)V

    .line 166
    const/4 v7, -0x1

    invoke-virtual {v6, v7}, Landroid/widget/TextView;->setTextColor(I)V

    .line 167
    invoke-virtual {v6, v12}, Landroid/widget/TextView;->setAllCaps(Z)V

    .line 168
    const/16 v7, 0xe

    int-to-float v7, v7

    invoke-virtual {v6, v7}, Landroid/widget/TextView;->setTextSize(F)V

    .line 169
    new-instance v7, Lalienkrishn/moderndialog/c;

    invoke-direct {v7, v2}, Lalienkrishn/moderndialog/c;-><init>(Landroid/app/Dialog;)V

    invoke-virtual {v6, v7}, Landroid/view/View;->setOnClickLis
