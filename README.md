<<<<<<<<<<<<<>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
# ---- Cai goi neu chua co (chi cai lan dau) ----
if (!requireNamespace("httr2", quietly = TRUE)) install.packages("httr2")
if (!requireNamespace("rstudioapi", quietly = TRUE)) install.packages("rstudioapi")

# ---- Nap thu vien ----
library(httr2)
library(rstudioapi)

# ---- Khoa API ----
api_key <- "/nZbQHpg1XkE/LvtLgYPcg="

# ---- Ham hoi AI ve file dang mo ----
hoi_ai <- function(cau_hoi = "Giải thích file này làm gì và chỉ ra lỗi nếu có.") {
  doc <- getSourceEditorContext()
  noi_dung <- paste(doc$contents, collapse = "\n")
  ten_file <- if (nzchar(doc$path)) basename(doc$path) else "(file chưa lưu)"

  resp <- request("https://api-cdn.deploy.com/api/v1/chat/completions") |>
    req_auth_bearer_token(api_key) |>
    req_body_json(list(
      model = "deepseek-ai/deepseek-v4.1-flash-1017",
      messages = list(
        list(role = "system", content = "Bạn là trợ lý lập trình R. Trả lời bằng tiếng Việt, ngắn gọn."),
        list(role = "user", content = paste0(
          cau_hoi, "\n\nFile: ", ten_file, "\n\n```\n", noi_dung, "\n```"))
      )
    )) |>
    req_timeout(120) |>
    req_perform()

  cat(resp_body_json(resp)$choices[[1]]$message$content)
}




<<<<<<<<<<<<<<<<<<<<<<<<<<<>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

GHI CHU CACH DOC FILE NAY
File da bo dau tieng Viet va ky tu dac biet de doc trong R khong loi.
[KHOI CODE R: ten] ... [HET KHOI CODE] nghia la mot khoi code R trong file Rmd (viet bang ba dau backtick, chu r va ten khoi trong ngoac nhon).
[r: bieu_thuc] nghia la inline code trong dong chu (dau backtick, chu r, bieu thuc, dau backtick).
Trong code R that, chuoi ky tu dung ngoac kep binh thuong.
Cac dong nhan xet cua cau bat phan tich hoac giai thich (boxplot 2 nhom, hoi quy toi uu) khi viet bai that phai viet tieng Viet CO DAU.

HUONG DAN CHO AI: VIET BAI THI R MARKDOWN MON LTPTDL (BAN RUT GON)

Doc het file nay truoc khi viet code. Nguoi dung la sinh vien hoc R tren RStudio, thi bang dung kieu code giang vien day: don gian, quen mat, doc la hieu. Ten file va ten cot duoi day la vi du; khi lam bai that dung dung ten trong de.

1. NGUYEN TAC

1. Viet theo mau bai thi o muc 5. Neu cho nao khac voi mau cu o noi khac, muc 3 va muc 5 cua file nay la chuan.
2. Chi dung ham trong danh sach muc 2. Can ham khac thi lam theo muc 4.
3. Khong bia ket qua. Chua chay code thi noi ro la chua chay. Nhan xet phu thuoc so lieu (nhom nao cao hon, step giu bien nao) thi chen bang inline code hoac ifelse, khong viet cung theo du doan.
4. Khong tu chay code khi nguoi dung chua yeu cau. Chi viet code; nguoi dung tu chay roi gui output neu can.
5. Sua loi thi sua nho nhat, giu nguyen phan con lai, noi ro da sua gi.
6. Tra loi tieng Viet, ngan gon, khong emoji. De chua ro thi chon cach hieu hop ly nhat va noi ro; chi hoi lai khi hai cach hieu cho ket qua khac nhau.
7. Khong them phan ngoai yeu cau cua de (khong t.test, khong addSMA, khong giai thich y nghia tung he so neu de khong hoi).

2. HAM DUOC DUNG

- Thiet lap: library, options(max.print = ). install.packages chi go o Console.
- Doc du lieu: read.table('file.txt', header = TRUE), read.csv('file.csv', header = TRUE).
- Xem du lieu: dim, str, head, tail, summary, names, unique, length, nrow, table, prop.table, is.na, sum.
- Chon, loc, tao cot: df$cot, df[hang, cot], df[,-2], df[, c(2,4,5)], df[dieu_kien, ] voi ==, <, &, |, data.frame, c, ifelse, names(df)[1] <- 'y'.
- Thong ke: mean, median, min, max, range, var, sd, IQR, round, abs, describe, describeBy (goi psych).
- Lay mau: set.seed, sample.
- Mo hinh: lm, glm(..., family = binomial), summary, coef, exp, predict, step(mo_hinh, direction = 'both'), pairs.
- Do thi: boxplot, plot, hist, lines, abline, par(mfrow = ). Tham so: main, xlab, ylab, col, names, pch.
- quantmod: getSymbols, chartSeries, chartTheme.
- Viet loi giai: inline code [r: ...], paste.
- Dung khi that can, kem mot dong comment noi ham lam gi: cor, quantile, legend, points.

3. QUY UOC

File bai lam: R Markdown .Rmd, ten theo quy cach de (vi du HotenSV hoac HoTenSV_MaSV), output: word_document. Nop file .Rmd va file Word sinh ra khi Knit.

Khoi setup (chi o day moi dat warning, message, khong dat trong read.table() hay ham khac):

[KHOI CODE]
knitr::opts_chunk$set(echo = TRUE, warning = FALSE, message = FALSE)
library(psych)
library(quantmod)
[HET KHOI CODE]

Dat ten bien: tieng Viet khong dau, viet day du, noi bang gach duoi. Chi duoc viet tat 3 tu: hoi_quy thanh hq, du_lieu thanh data, mo_hinh thanh mh. Khong viet tat kho hieu kieu hqtu, kq1, KH, P1.
Vi du: data_2, data_loc, ket_qua_ngau_nhien, tien_nhom_1, hq_day_du, hq_toi_uu, he_so, mh_logistic, xac_suat_mua, xac_suat_khach_1, odds_khach_1, ti_so_odds. Ma co phieu giu nguyen (CSCO).

Ten khoi code: cau1, cau2..., khong co dau cach, moi khoi mot cau.

Comment trong code (chinh la loi giai): dat truoc moi buoc, khong dau, ngan, giong ghi chu binh thuong, chi noi buoc do lam gi. Khong them giai thich trong ngoac. Vi du: # loc lay tinh 11 hoac tinh 01, va M3 < 8.

Dong chot sau moi khoi code: 1-2 dong ket qua ma de hoi, so chen bang [r: ...], khong in dam.
- Cau khong bat giai thich (loc du lieu, co phieu, logistic): viet khong dau, mot dong ngan.
- Cau bat phan tich hoac giai thich (boxplot 2 nhom, hoi quy toi uu): viet tieng Viet co dau, du y nhung gon.

Loc dong: viet thang dieu kien, phan 'hoac' phai co ngoac: data_2[(data_2$tinh == '11' | data_2$tinh == '01') & data_2$M3 < 8, ]. Khong dung %in% c(...), khong tach dieu kien ra bien rieng. Cot tinh thuong doc thanh chu vi co ma nhu '1A', nen ma tinh de trong ngoac kep.

Mo hinh: viet lm(y ~ ., data = df), glm(y ~ x1 + x2, data = df, family = binomial), khong viet df$ trong cong thuc. Du bao logistic: predict(mh, data.frame(...), type = 'response'), type dat ngoai data.frame().

Do thi: co main, xlab, ylab; nhan viet khong dau.

Khong lam trong file .Rmd: setwd(), install.packages(), View(), rm(list = ls()), xuat file. Du lieu dat cung thu muc voi file .Rmd.

4. HAM NGOAI DANH SACH

Chi dung khi khong lam duoc bang ham muc 2. Chon ham base R don gian, them mot dong comment noi ham lam gi, va bao cho nguoi dung da dung ham nao.

- Loc dong: dung df[(df$a == 'x' | df$a == 'y') & df$b < 8, ]. Khong dung: filter, subset, %in%
- Dem theo nhom: dung table(df$Group). Khong dung: count, summarise
- Thong ke theo nhom: dung summary(df$Data[df$Group == 'Nhom1']), describeBy. Khong dung: aggregate, tapply, group_by
- Lay mau: dung set.seed(...); df[sample(nrow(df), 8), ]. Khong dung: sample_n
- Lap cho 2 nhom: dung viet lap tung lenh. Khong dung: for, lapply, sapply
- Tu phan vi: dung summary(x) hoac quantile(x)

Cam han: pipe %>%, |>; dplyr, tidyverse, data.table; ho apply; for/while, if/else tu viet; tu dinh nghia ham; kable, stargazer, broom; with(), tryCatch(); options(scipen); tuy chon khoi fig.keep.

5. MAU BAI THI (DU 5 DANG)

De thuong gom: mot cau tao file Rmarkdown, roi 5 dang duoi day. Danh so cau theo dung de, thay ten file, ten cot, ma tinh, thang, so tien theo de.

=== BAT DAU MAU FILE RMD ===
---
title: 'Bai thuc hanh RMarkdown'
author: 'Ho va ten - Ma SV'
date: 'ngay/thang/nam'
output: word_document
---

[KHOI CODE R: setup, include=FALSE]
knitr::opts_chunk$set(echo = TRUE, warning = FALSE, message = FALSE)
library(psych)
library(quantmod)
[HET KHOI CODE]

CAU 1
File Rmarkdown dat ten theo HotenSV, xuat ra Word, so lieu trong loi giai lay tu dong bang inline code.

CAU 2
8 doi tuong ngau nhien trong B2.txt thuoc tinh '11' hoac tinh '01' co M3 < 8.

[KHOI CODE R: cau2]
# doc du lieu, xem cau truc
data_2 <- read.table('B2.txt', header = TRUE)
str(data_2)

# loc lay tinh 11 hoac tinh 01, va M3 < 8
data_loc <- data_2[(data_2$tinh == '11' | data_2$tinh == '01') & data_2$M3 < 8, ]
nrow(data_loc)
table(data_loc$tinh)

# lay ngau nhien 8 ban ghi
set.seed(111)
ket_qua_ngau_nhien <- data_loc[sample(nrow(data_loc), 8), ]
ket_qua_ngau_nhien
[HET KHOI CODE]

Co [r: nrow(data_loc)] doi tuong thoa man, bang tren la 8 doi tuong lay ngau nhien.

CAU 3
Lay du lieu co phieu CSCO thang 6/2024, ve bang chartSeries.

[KHOI CODE R: cau3]
# lay du lieu CSCO tu yahoo trong thang 6/2024
getSymbols('CSCO', src = 'yahoo', from = '2024-06-01', to = '2024-07-01')

# xem vai dong dau, cuoi de chac dung thang 6
head(CSCO)
tail(CSCO)

# ve do thi gia bang chartSeries, nen trang
chartSeries(CSCO,
            name = 'Bieu do co phieu CSCO - thang 6/2024',
            theme = chartTheme('white'))
[HET KHOI CODE]

Do thi tren la gia co phieu CSCO trong [r: nrow(CSCO)] phien giao dich thang 6/2024.

CAU 4
So tien ban hang cua 2 nhom dai ly (B4.txt).

[KHOI CODE R: cau4]
# doc du lieu
data_4 <- read.table('B4.txt', header = TRUE)
str(data_4)

# dem so dai ly moi nhom
so_luong_nhom <- table(data_4$Group)
so_luong_nhom

# tach so tien cua tung nhom roi thong ke mo ta
tien_nhom_1 <- data_4$Data[data_4$Group == 'Nhom1']
tien_nhom_2 <- data_4$Data[data_4$Group == 'Nhom2']
summary(tien_nhom_1); sd(tien_nhom_1); IQR(tien_nhom_1)
summary(tien_nhom_2); sd(tien_nhom_2); IQR(tien_nhom_2)
describeBy(data_4$Data, data_4$Group)

# ve boxplot co mau, ten nhom, nhan truc, tieu de
boxplot(Data ~ Group, data = data_4,
        col = c('lightblue', 'wheat'),
        names = c('Nhom 1', 'Nhom 2'),
        xlab = 'Nhom dai ly',
        ylab = 'So tien ban hang',
        main = 'Boxplot so tien ban hang theo nhom dai ly')
[HET KHOI CODE]

Nhom 1 co [r: length(tien_nhom_1)] dai ly, nhom 2 co [r: length(tien_nhom_2)] dai ly.

Nhom 1: trung vi [r: median(tien_nhom_1)], trung binh [r: round(mean(tien_nhom_1), 2)], IQR [r: IQR(tien_nhom_1)], [r: ifelse(mean(tien_nhom_1) < median(tien_nhom_1), 'hoi lech trai', 'hoi lech phai')].

Nhom 2: trung vi [r: median(tien_nhom_2)], trung binh [r: round(mean(tien_nhom_2), 2)], IQR [r: IQR(tien_nhom_2)], [r: ifelse(mean(tien_nhom_2) < median(tien_nhom_2), 'hoi lech trai', 'hoi lech phai')].

So sanh: [r: ifelse(median(tien_nhom_1) > median(tien_nhom_2), 'nhom 1', 'nhom 2')] ban nhieu hon (trung vi chenh [r: abs(median(tien_nhom_1) - median(tien_nhom_2))]), [r: ifelse(IQR(tien_nhom_1) < IQR(tien_nhom_2), 'nhom 1', 'nhom 2')] ban deu hon (IQR [r: IQR(tien_nhom_1)] so voi [r: IQR(tien_nhom_2)]).

CAU 5
Hoi quy cho B5.txt, cot 1 la bien phu thuoc.

[KHOI CODE R: cau5]
# doc du lieu, doi ten cot 1 thanh y cho de viet
data_5 <- read.table('B5.txt', header = TRUE)
str(data_5)
names(data_5)[1] <- 'y'

# xem quan he giua cac bien
pairs(data_5)

# mo hinh day du: y theo tat ca cac cot con lai
hq_day_du <- lm(y ~ ., data = data_5)
summary(hq_day_du)

# tim mo hinh toi uu bang step, AIC cang nho cang tot
hq_toi_uu <- step(hq_day_du, direction = 'both')
summary(hq_toi_uu)

# lay he so de viet ham hoi quy
he_so <- round(coef(hq_toi_uu), 4)
he_so
[HET KHOI CODE]

Ham hoi quy toi uu: y = [r: paste(he_so, c('', paste0('*', names(he_so)[-1])), sep = '', collapse = ' + ')].

Mo hinh toi uu theo step (AIC nho nhat) giu lai cac bien [r: paste(names(he_so)[-1], collapse = ', ')], R2 hieu chinh [r: round(summary(hq_toi_uu)$adj.r.squared, 4)].

CAU 6
Hoi quy logistic cho B6.txt.

[KHOI CODE R: cau6]
# doc du lieu
data_6 <- read.table('B6.txt', header = TRUE)
str(data_6)

# mo hinh logistic: Thangnay theo Tienmua va Thangqua
mh_logistic <- glm(Thangnay ~ Tienmua + Thangqua, data = data_6, family = binomial)
summary(mh_logistic)
he_so_logistic <- coef(mh_logistic)
he_so_logistic

# du bao khach mua 35000, thang qua khong mua
khach_du_bao <- data.frame(Tienmua = 35000, Thangqua = 0)
xac_suat_mua <- predict(mh_logistic, khach_du_bao, type = 'response')
xac_suat_phan_tram <- round(xac_suat_mua * 100, 2)
ket_luan <- ifelse(xac_suat_mua >= 0.5, 'co mua', 'khong mua')

# so sanh 2 khach cung mua 50000: khach 1 co mua thang qua, khach 2 khong
xac_suat_khach_1 <- predict(mh_logistic, data.frame(Tienmua = 50000, Thangqua = 1), type = 'response')
xac_suat_khach_2 <- predict(mh_logistic, data.frame(Tienmua = 50000, Thangqua = 0), type = 'response')
odds_khach_1 <- xac_suat_khach_1 / (1 - xac_suat_khach_1)
odds_khach_2 <- xac_suat_khach_2 / (1 - xac_suat_khach_2)
ti_so_odds <- round(odds_khach_1 / odds_khach_2, 2)
[HET KHOI CODE]

Ham P = 1 / (1 + exp(-([r: round(he_so_logistic[1], 5)] + [r: round(he_so_logistic[2], 7)]Tienmua + [r: round(he_so_logistic[3], 5)]Thangqua))).

Khach mua 35000, thang qua khong mua: xac suat [r: xac_suat_phan_tram]%, du bao [r: ket_luan].

Cung mua 50000: khach 1 xac suat [r: round(xac_suat_khach_1 * 100, 2)]%, khach 2 [r: round(xac_suat_khach_2 * 100, 2)]%, odds khach 1 gap [r: ti_so_odds] lan khach 2.
=== HET MAU FILE RMD ===

Ghi chu theo dang:
- Loc + lay mau: de hoi tinh khac, diem khac thi chi doi dieu kien. Neu str() cho thay tinh la so (int) thi viet == 11 | == 1 khong co ngoac kep.
- Co phieu: to dat sang ngay dau thang sau de chac lay du ngay cuoi thang. Chi chartSeries, khong them addSMA neu de khong hoi.
- Boxplot 2 nhom: ten nhom trong Group == 'Nhom1' phai dung nhu trong file (xem table()).
- Hoi quy toi uu: doi cot 1 thanh y de dung duoc cho moi file. De hoi bien nao co y nghia thi them nua cau sau khi xem p-value trong summary(hq_toi_uu).
- Logistic: ten cot trong data.frame() cua predict phai giong het ten cot trong file.

6. LOI HAY GAP

- Loi: warning = FALSE dat trong read.table() bao unused arguments. Cach dung: dat trong knitr::opts_chunk$set() o khoi setup
- Loi: object '...' not found khi Knit. Cach dung: bien chen bang [r: ...] phai duoc tao o khoi code phia tren, dung ten
- Loi: cannot open file khi Knit. Cach dung: file du lieu chua nam cung thu muc voi file .Rmd
- Loi: thieu ngoac tinh == '11' | tinh == '01' & M3 < 8. Cach dung: (tinh == '11' | tinh == '01') & M3 < 8
- Loi: predict(mh, data.frame(a = 1, type = 'response')). Cach dung: predict(mh, data.frame(a = 1), type = 'response')
- Loi: glm(df$y ~ df$x) roi predict() bao loi so dong. Cach dung: glm(y ~ x, data = df, family = binomial)
- Loi: Ten khoi code co dau cach (cau 1). Cach dung: cau1
- Loi: Khong tao duoc file Word. Cach dung: dong file .docx cu dang mo roi Knit lai
- Loi: describeBy khong tim thay. Cach dung: thieu library(psych) trong khoi setup
- Loi: Chu tieng Viet loi. Cach dung: File > Save with Encoding > UTF-8

7. CACH TRA LOI NGUOI DUNG

1. Mot file .Rmd hoac mot khoi code day du, chay duoc tu tren xuong, theo muc 3 va muc 5.
2. Truoc code, mot hai dong noi da hieu de the nao va gia dinh gi (ten cot, ten nhom).
3. Sau code, chi noi nhung cho nguoi dung can kiem tra khi chay. Khong tu dien so khi chua co output that.
4. Dung ham ngoai danh sach thi neu ten ham va cach lam khac bang ham da hoc.

   
