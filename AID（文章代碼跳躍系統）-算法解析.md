 作者  dust (灰塵)                                                 站內  dust
 標題  [ToDo] 文章代碼跳躍系統 (ver 1.1)
 時間  2009/11/24 Tue 15:36:28

1.使用linear search

2.按鍵為'#'

3.僅能使用至2106年。時候到了請聯絡原作者(誤)

4.格式支援"#RFVRN042"與"RFVRN042" ('#'開頭與無'#'開頭)

5.支援直接跨越看板的文章代碼，
  格式為 #AID (板名)         例如 #RFVRN042 (dust) 這樣

  在Query介面中也會以這樣的形式出現。使用後就會直接跳至該看板


======= 現在版本: 1.1 ========
查詢介面
```
☆ 板主:dust               Team. dual-Nest @二週目                看板≡dust≡
[←]離開 [→]閱讀 [^P]發表 [b]進板畫面 [d]刪除 [V]投票 [TAB]精華區 [h]說明
  編號     日 期 作  者       文  章  標  題                評:○  人氣:1
   581 t   11/04 dust         ◇ [低調] zap
   582 m   11/04 dust         ◇ [筆記] BRH在記憶體中的狀況
   583   1 11/04 dust         ◇ [筆記] BRC 說明
   584     11/04 dust         ◇ [草稿] Comment Reading History
   585     11/06 dust         ◇ [文件] CRH實作理論
   586 # 3 11/08 dust         ◇ [ToDo] 看板已讀功能調整
   587     11/09 dust         ◇ [歌詞] tod und feuer
   588     11/09 dust         ◇ [歌詞] Dreaming
   589     11/09 dust         ◇ [歌詞] 火　feat.月子
   590   1 11/17 dust         ◇ [ToDo] 完全殲滅ZAP
┌─────────────────────────────────────┐
│ 文章代碼(AID): #DQ190Jco (dust)   [極光鯨藍]                             │
│ 標題: [ToDo] manage.c 板主名單樣式重繪不具合修正 (極光限定)              │
│ 作者: dust (站內發表)                     屬性: #  M                     │
└─────────────────────────────────────┘
>_ 596 # 1 11/24 dust         ◇ [ToDo] manage.c 板主名單樣式重繪不具合修正 (
   597   1 11/24 dust         ◇ [炫耀] ◢▆▅▄▃崩╰(〒皿〒)╯潰▃▄▅▇◣
   598 #   11/24 dust         ◆ [ToDo] 文章代碼搜尋系統 (0.5)
   599   0 11/24 dust         ◇ [記事本] AIDs製作排程
   600 m   11/27 dust         ◇ [文件] CRH技術文件 (for 0.99beta)
 文章列表  (ry)回信 (S/a)搜尋/標題/作者 (~G)串列搜尋 (x)轉錄 (V)投票 (u)新聞
```
值得注意的一點是畫面作用中時，游標仍會停在原本的位置上。
看起來會很爽 XDD

標題過長時會把前面的字樣省掉，變成：
```
│ [測試] 這是最長長長長長長長長長長長長長長長長長長長長長長長長長長的標題w │
```
話說這樣的長度(72bytes)就連more的Header都放不下XD



======= 編碼原理說明 ========
```
encode matrix       decode matrix
 1  0  1  0          1  0 -1  0
 1  1  0  1         -1  2  1 -1
 0  0  1  0          0  0  1  0
 1  1  0  2          0 -1  0  1
```
所有的文章代碼(AID)都是經過一特定的transformation後再編碼成一個英數混合字串。


在2106年2月來臨前，文章的 chrono 皆可寫成一共八位的16進制數字。

把各位數字以 column major 的順序塞進4x2的矩陣，
接著和 encode matrix 相乘得到一個新的4x2的矩陣，
再以 row major 順序轉成一數列後編碼輸出成一個8bytes長的字串。
```
    (4AE8620A)        4  6                          18  6
例如1256743434會轉出 10  2 ，以編碼矩陣處理後會變成 22 18 ，
                     14  0                          14  0
                      8 10                          30 28

接著轉成數列 18   6  22  18  14   0  30  28
再編碼成字串 'R' 'F' 'V' 'R' 'N' '0' '5' '3' →RFVRN053即為1256743434對應的AID

透過此種規則所生成的AID共需要61種字元表示，在此使用了0~9、a~z和A~X。
```


解碼只要反轉所有步驟即可。





: post.c: 新增 post_aidjump() 於某處
```
static int
post_aidjump(xo)        /* dust.091215: AID跳躍功能(ver 1.1) */
  XO *xo;
{
  char aid[32], *brdname, fpath[64];
  int pos, max, szbuf, chrono, i, match, newbno;
  usint ufo_backup;
  HDR *buffer;
  FILE *fp;


  if (!vget(b_lines, 0, "請輸入文章代碼(AID)： #", aid, sizeof(aid), DOECHO))
    return XO_FOOT;

  /* AID解碼 */
  chrono = aid_decode(aid);
  if(chrono == -1)      /* 無法解析成chrono，代表所輸入的AID格式錯誤 */
  {
    vmsg("這不是正確格式的AID，請重新輸入");
    return XO_FOOT;
  }

  /* 板名解析 (AID jump ver 1.1 特有功能) */
  brdname = strchr(aid, '(');
  if(brdname)
  {
    strtok(brdname++, ")");     /* 標準格式會帶有括號，去掉 */
    if(valid_brdname(brdname))
    {
      newbno = brd_bno(brdname);
      if(newbno >= 0 && (brd_bits[newbno] & BRD_L_BIT))
      {
        if(newbno == currbno)   /* 是當前看板，不需要換xo_pool[] */
          brdname = NULL;
        else if(!(brd_bits[newbno] & BRD_R_BIT))
        {
          vmsg("無法閱\讀此看板");
          return XO_FOOT;
        }
      }
      else
      {
        vmsg("此看板不存在");
        return XO_FOOT;
      }
    }
    else
    {
      vmsg("這不是正確格式的AID，請重新輸入");
      return XO_FOOT;
    }
  }

  if(brdname)
    brd_fpath(fpath, brdname, fn_dir);
  else
    brd_fpath(fpath, currboard, fn_dir);

  max = szbuf = rec_num(fpath, sizeof(HDR));

  if(max <= 0)          /* 該看板沒有文章就直接當成找不到文章 */
  {
    vmsg("找不到文章");
    return XO_FOOT;
  }

  if(!(fp = fopen(fpath, "rb")))
  {
    move(b_lines, 0);
    clrtoeol();
    outs("AID jump error: 無法開啟此看板的索引檔 ");
    vkey();
    return XO_FOOT;
  }

  /* 決定 I/O buffer 的大小 */
  do
  {
    buffer = (HDR*) malloc(sizeof(HDR) * szbuf);
    szbuf = szbuf/2 + 1;
  }while(!buffer && szbuf > 2);

  if(!buffer)
  {
    fclose(fp);
    move(b_lines, 0);
    clrtoeol();
    outs("AID jump error: 搜尋用空間配置失敗。請再試一次或稍後再試 ");
    vkey();
    return XO_FOOT;
  }

  /* 搜尋程序 */
  match = 0;
  i = szbuf;
  for(pos = 0; pos < max; pos++)
  {
    if(i >= szbuf)
    {
      fread(buffer, szbuf, sizeof(HDR), fp);
      i = 0;
    }

    if(buffer[i].chrono == chrono)
    {
      match = 1;
      break;
    }

    i++;
  }

  free(buffer);
  fclose(fp);

  if(!match)    /* 沒找到文章 */
  {
    vmsg("找不到文章");
    return XO_FOOT;
  }

  if(brdname)           /* AID jump v1.1: 跨看板式AID */
  {
    brd_bits[newbno] |= BRD_V_BIT;
    ufo_backup = cuser.ufo;
    cuser.ufo &= ~UFO_BRDNOTE;
    XoPost(newbno);
    cuser.ufo = ufo_backup;
  }

  xz[XZ_POST - XO_ZONE].xo->pos = pos;  /* 跳至該篇文章 */
  return XZ_POST;
}



: post.c 新增 post_query() 於某處

static int
post_query(xo)      /* dust.091213: 顯示文章資訊 */
  XO *xo;
{
  HDR *ghdr;
  char owner[80], aid[16];
  char xmodes[64] = "";
  int cx, cy, mode, olen, xlen;

  ghdr = (HDR *) xo_pool + (xo->pos - xo->top);

  /* 處理作者資訊 */
  strcpy(owner, ghdr->owner);
  strtok(owner, "@");
  olen = strlen(owner);
  if(olen > 24)
  {
    olen = 24;
    owner[24] = '\0';
  }

  if(strtok(NULL, "\n"))
    strcat(owner, " \033[1;30m(站外發信)\033[m");
  else
    strcat(owner, " \033[1;30m(站內發表)\033[m");

  /* 處理文章屬性資訊 */
  mode = ghdr->xmode;
  if(mode & POST_RESERVED)
    strcat(xmodes, "!  ");
  if(mode & POST_DONE)
    strcat(xmodes, "S  ");
  if(mode & POST_RESTRICT)
    strcat(xmodes, "X  ");
  if(mode & POST_SPMS)
    strcat(xmodes, "#  ");
  if(mode & POST_MARKED)
    strcat(xmodes, "M  ");
  if(mode & POST_DELETE)
    strcat(xmodes, "T  ");

  xlen = strlen(xmodes);
  if(xlen > 25)
  {
    xlen = 25;
    xmodes[25] = '\0';
  }

  if(*xmodes == '\0')
  {
    sprintf(xmodes, "\033[1;30m(無)\033[m");
    xlen = 4;
  }

  aid_encode(ghdr->chrono, aid);


  /* 繪圖段 */
  getyx(&cy, &cx);
  grayout(0, cy - 1, GRAYOUT_DARK);
  grayout(cy + 1, b_lines, GRAYOUT_DARK);

  if(cy <= b_lines/2 + 1)
    move(cy + 1, 0);
  else
    move(cy - 5, 0);
  outs("┌──────────────────────────────────
───┐\n");

  /* dust.091213: 在此假定站名長度為8bytes，如果長度不是8請修改第四參數 */
  /* dust.091213: 在此假定站名長度為8bytes，如果長度不是8請修改第四參數 */
  prints("│ 文章代碼(AID): \033[1m#%s (%s)\033[m   \033[1;36m[%s]\033m%-*s│
\n", aid, currboard, BBSNAME, 33 - strlen(currboard), "");
  if(strlen(ghdr->title) > 67)
    prints("│ %-73s│\n", ghdr->title);
  else
    prints("│ \033[1m標題:\033[m %-67s│\n", ghdr->title);
  prints("│ \033[1m作者:\033[m %s%-*s\033[1m屬性:\033[m %s%-*s│\n", owner,
25 - olen, "", xmodes, 25 - xlen, "");

  outs("└──────────────────────────────────
───┘");
  move(cy, cx);
  vkey();

  return post_head(xo);
}
```


: post.c: post_state() 砍掉重練
```
static int
post_state(xo)      /* dust.091213: 顯示文章資訊(站務專用版) */
  XO *xo;
{
  HDR *ghdr;
  char fpath[64];
  struct stat st;
  int mode;
  char xmodes[64] = "";

  if(!HAS_PERM(PERM_ALLBOARD))
    return XO_NONE;

  ghdr = (HDR *) xo_pool + (xo->pos - xo->top);

  hdr_fpath(fpath, xo->dir, ghdr);
  mode = ghdr->xmode;

  /* dust.071116 :未來新增屬性時要手動修改這裡...... */
  if(mode & POST_RESERVED)
    strcat(xmodes, "!  ");
  if(mode & POST_DONE)
    strcat(xmodes, "S  ");
  if(mode & POST_RESTRICT)
    strcat(xmodes, "X  ");
  if(mode & POST_SPMS)
    strcat(xmodes, "#  ");
  if(mode & POST_MARKED)
    strcat(xmodes, "M  ");
  if(mode & POST_DELETE)
    strcat(xmodes, "T  ");

  if(*xmodes == '\0')
    strcpy(xmodes,"\033[1;30m(無)\033[m");

  move(8, 0);
  clrtobot();

  /* floatJ.080308: 修改視覺樣式 */

  /* dust.071126: 這裡的符號不太被vim支援，修改時請小心"幻視"現象 */
  outs("\033[1;35m▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
▁▁▁▁▁▁▁▁▁\033[m\n");
  outs("\033[1;33;45m★\033[37m   以下是您所查詢的文章資訊　　　　
                             \033[m\n");

  prints("\n\033[1m編號: \033[m%d", xo->pos+1);

  outs("\n\033[1m標題: \033[m");
  if (chkrestrict(ghdr) || (currbattr & BRD_XRTITLE))
    outs(ghdr->title);
  else
    outs("\033[1;30m<< 模糊的雪花 >>\033[m");

  prints("\n\033[1m作者: \033[m%s", ghdr->owner);
  prints("\n\033[1m暱稱: \033[m%s", ghdr->nick);
  prints("\n\033[1m日期: \033[m%s", ghdr->date);
  prints("\n\033[1m屬性: \033[m%s", xmodes);

  outs("\n\033[1m路徑: \033[m");
  if(chkrestrict(ghdr))
    outs(fpath);
  else
    outs("\033[31m(Sorry, but you don\'t have the permission.)\033[m");

  mode = stat(fpath, &st);
  outs("\n\033[1m大小: \033[m");
  if(!mode)
    prints("%d byte%s", st.st_size, st.st_size > 1 ? "s" : "");
  else
    outs("\033[1;30m(讀取失敗)\033m");

  outs("\n\033[1mMDT : \033[m");
  if(!mode)
    outs(Btime(&st.st_mtime));
  else
    outs("\033[1;30m(讀取失敗)\033m");

  prints("\n\033[1mCHT : \033[m%s         ", Btime(&ghdr->chrono));
  prints("\n\033[1mSTT : \033[m%s", Btime(&ghdr->stamp));

  outs("\n\033[35m──────────────────────────────
─────────\033[m");
  vmsg(NULL);

  return post_body(xo);
}
```


: 新增 lib/aid_codec.c

內容請至 http://tcirc.twbbs.org/~dust/aid_codec.c 下載。

