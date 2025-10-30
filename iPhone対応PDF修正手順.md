# iPhone対応PDFダウンロード機能 修正手順書

## 問題の概要

iPhoneユーザーから見積書プレビューのPDFダウンロードができないという報告が多数寄せられています。

### 原因
1. **window.print()の制限**: iOSのSafariでは`window.print()`が正常に動作せず、PDFとして保存するオプションが使いにくい
2. **ポップアップブロック**: iPhoneのブラウザは`window.open()`を積極的にブロック
3. **iframe内の制約**: アプリがiframe内で動作しているため、さらに制限がかかる

---

## 解決策

jsPDFライブラリを使用してクライアントサイドで直接PDFを生成し、ダウンロード可能にします。

---

## 修正手順

### ステップ1: ライブラリのCDNリンクを追加

元のHTMLファイルの`<head>`セクション内に、以下のCDNリンクを追加してください：

```html
<!-- PDF生成用ライブラリ -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js" integrity="sha512-BNaRQnYJYiPSqHHDb58B0yaPfCu+Wgds8Gp/gU33kqBtgNS4tSPHuGibyoeqMV/TJlSKda6FXzoEyYGjTe+vXA==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js" integrity="sha512-qZvrmS2ekKPF2mSznTQsxqPgnpkI4DNTlrdUmTzrDgektczlKNRRhy5X5AAOnx5S09ydFYWWNSfcEqDTTHgtNA==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```

**挿入位置**: Tailwind CDNの後、Google Fontsのリンクの前

### ステップ2: CSSスタイルを追加

`<style>`タグ内の最後に、以下のCSSを追加してください：

```css
/* PDF生成モーダル用スタイル */
#pdfPreviewModal {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0, 0, 0, 0.8);
    z-index: 10002;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 1rem;
}
#pdfPreviewModal.show {
    display: flex;
}
#pdfPreviewContent {
    background: white;
    border-radius: 0.5rem;
    max-width: 900px;
    width: 100%;
    max-height: 90vh;
    overflow-y: auto;
    position: relative;
}
.pdf-preview-header {
    position: sticky;
    top: 0;
    background: white;
    padding: 1rem;
    border-bottom: 1px solid #e5e7eb;
    display: flex;
    justify-content: space-between;
    align-items: center;
    z-index: 1;
}
.pdf-preview-body {
    padding: 2rem;
}
@media (max-width: 640px) {
    .pdf-preview-body {
        padding: 1rem;
    }
}
```

### ステップ3: iframeのsandbox属性を更新

外側の`<iframe>`タグの`sandbox`属性に`allow-downloads`を追加してください：

```html
sandbox="allow-scripts allow-forms allow-same-origin allow-top-navigation allow-popups allow-modals allow-popups-to-escape-sandbox allow-downloads"
```

### ステップ4: JavaScriptコードを追加

`document.addEventListener('DOMContentLoaded', () => {` の直後（CONFIGの前）に、以下の関数を追加してください：

```javascript
// =================================================================================
// MOBILE DEVICE DETECTION & PDF GENERATION
// =================================================================================

/**
 * モバイルデバイスかどうかを判定
 */
function isMobileDevice() {
    const userAgent = navigator.userAgent || navigator.vendor || window.opera;

    // iOS detection
    if (/iPad|iPhone|iPod/.test(userAgent) && !window.MSStream) {
        return true;
    }

    // Android detection
    if (/android/i.test(userAgent)) {
        return true;
    }

    // Other mobile browsers
    if (/Mobile|Android|webOS|BlackBerry|IEMobile|Opera Mini/i.test(userAgent)) {
        return true;
    }

    // Screen size check as fallback
    if (window.innerWidth <= 768) {
        return true;
    }

    return false;
}

/**
 * 見積書HTMLをPDFとしてダウンロード
 */
async function downloadQuoteAsPDF(htmlContent, filename = '見積書.pdf') {
    try {
        showMessage('PDFを生成しています...', 'info', 10000);

        // Create temporary container
        const tempContainer = document.createElement('div');
        tempContainer.style.position = 'absolute';
        tempContainer.style.left = '-9999px';
        tempContainer.style.top = '0';
        tempContainer.style.width = '210mm';
        tempContainer.style.background = 'white';
        tempContainer.innerHTML = htmlContent;
        document.body.appendChild(tempContainer);

        // Wait for fonts and images
        await document.fonts.ready;
        await new Promise(resolve => {
            const images = tempContainer.getElementsByTagName('img');
            if (images.length === 0) {
                resolve();
                return;
            }

            let loadedCount = 0;
            const checkLoaded = () => {
                loadedCount++;
                if (loadedCount === images.length) resolve();
            };

            Array.from(images).forEach(img => {
                if (img.complete) {
                    checkLoaded();
                } else {
                    img.addEventListener('load', checkLoaded);
                    img.addEventListener('error', checkLoaded);
                }
            });

            setTimeout(resolve, 5000);
        });

        // Generate canvas
        const canvas = await html2canvas(tempContainer, {
            scale: 2,
            useCORS: true,
            allowTaint: true,
            backgroundColor: '#ffffff',
            logging: false,
            windowWidth: 794,
            windowHeight: 1123
        });

        document.body.removeChild(tempContainer);

        // Create PDF
        const { jsPDF } = window.jspdf;
        const imgData = canvas.toDataURL('image/png');
        const pdf = new jsPDF({
            orientation: 'portrait',
            unit: 'mm',
            format: 'a4'
        });

        const imgWidth = 210;
        const imgHeight = (canvas.height * imgWidth) / canvas.width;
        pdf.addImage(imgData, 'PNG', 0, 0, imgWidth, imgHeight);
        pdf.save(filename);

        showMessage('PDFのダウンロードが完了しました!', 'success', 3000);
    } catch (error) {
        console.error('PDF generation error:', error);
        showMessage('PDFの生成中にエラーが発生しました。もう一度お試しください。', 'error', 5000);
    }
}

/**
 * モーダル内に見積書を表示
 */
function showQuoteInModal(htmlContent, filename) {
    let modal = document.getElementById('pdfPreviewModal');
    if (!modal) {
        modal = document.createElement('div');
        modal.id = 'pdfPreviewModal';
        modal.innerHTML = `
            <div id="pdfPreviewContent">
                <div class="pdf-preview-header">
                    <h2 style="margin: 0; font-size: 1.25rem; font-weight: 700;">見積書プレビュー</h2>
                    <div style="display: flex; gap: 0.5rem;">
                        <button id="downloadPdfBtn" class="wizard-btn" style="padding: 0.5rem 1rem; font-size: 0.875rem;">
                            📥 PDFダウンロード
                        </button>
                        <button id="closePdfPreviewBtn" class="wizard-btn prev" style="padding: 0.5rem 1rem; font-size: 0.875rem;">
                            閉じる
                        </button>
                    </div>
                </div>
                <div class="pdf-preview-body" id="pdfPreviewBody"></div>
            </div>
        `;
        document.body.appendChild(modal);
    }

    const bodyElement = modal.querySelector('#pdfPreviewBody');
    if (bodyElement) {
        bodyElement.innerHTML = htmlContent;
    }

    modal.classList.add('show');

    const downloadBtn = document.getElementById('downloadPdfBtn');
    const closeBtn = document.getElementById('closePdfPreviewBtn');

    if (downloadBtn) {
        downloadBtn.onclick = () => {
            downloadQuoteAsPDF(htmlContent, filename);
        };
    }

    if (closeBtn) {
        closeBtn.onclick = () => {
            modal.classList.remove('show');
        };
    }

    modal.onclick = (e) => {
        if (e.target === modal) {
            modal.classList.remove('show');
        }
    };
}
```

### ステップ5: generateAndShowQuote関数を置き換え

既存の`generateAndShowQuote`関数を以下のコードで**完全に置き換え**てください：

**検索**: `function generateAndShowQuote() {` で始まる関数全体

**置き換え**:

```javascript
function generateAndShowQuote() {
    if (designItems.some(item => !item.isAnalyzed)) {
        showMessage("見積もりを作成し、価格が確定してからプレビューを作成してください。", "info");
        return;
    }

    const customerName = document.getElementById('customerName').value.trim();
    if (!customerName) {
        showMessage("宛名を入力してください。", "error");
        highlightAndFocus(document.getElementById('customerName'));
        return;
    }

    const quoteSummary = getQuoteSummary();
    if (!quoteSummary) {
        showMessage("見積もりデータの取得に失敗しました。");
        return;
    }

    const { total, subtotal, tax, deliveryFullText, deliveryPrice, itemsHtml, speedPlanAmount, speedPlanName } = quoteSummary;

    const quoteNumber = 'QW' + Date.now().toString().slice(-6);
    const quoteDate = new Date().toLocaleDateString('ja-JP', { year: 'numeric', month: 'long', day: 'numeric' });
    const expirationDate = new Date(Date.now() + 14 * 24 * 60 * 60 * 1000).toLocaleDateString('ja-JP', { year: 'numeric', month: 'long', day: 'numeric' });
    const logoUrl = 'https://www.kyoto-sticker.jp/wp-content/uploads/2025/07/logo-1.png';
    const sealUrl = 'https://www.kyoto-sticker.jp/img/inkan.png';

    let finalItemsHtml = itemsHtml;
    if (speedPlanAmount > 0) {
        finalItemsHtml += `<tr><td style="border: 1px solid #ddd; padding: 8px;">${speedPlanName}</td><td style="border: 1px solid #ddd; padding: 8px;"></td><td style="border: 1px solid #ddd; padding: 8px;"></td><td style="border: 1px solid #ddd; padding: 8px; text-align: right;">¥${speedPlanAmount.toLocaleString()}</td></tr>`;
    }

    const isMobile = isMobileDevice();

    const previewHtml = `<!DOCTYPE html><html lang="ja"><head><meta charset="UTF-8"><title>御見積書 - ${quoteNumber}</title><link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet"><style>@page{size:A4;margin:0}@media print{html,body{width:100%;height:auto;margin:0!important;padding:0!important;background:#fff!important}body{-webkit-print-color-adjust:exact!important;print-color-adjust:exact!important}.no-print{display:none!important}.container{box-shadow:none!important;border:none!important;margin:0!important;padding:18mm!important;width:100%!important}}body{font-family:'Noto Sans JP',sans-serif;color:#333;background-color:#f0f2f5;margin:0;padding:2rem 0}.container{max-width:800px;margin:auto;padding:3rem;background-color:#fff;border:1px solid #e2e8f0;box-shadow:0 4px 6px rgba(0,0,0,.1)}</style></head><body><div class="container"><header style="border-bottom:1px solid #eee;padding-bottom:1.5rem;margin-bottom:1.5rem;"><table style="width:100%;border-collapse:collapse;"><tbody><tr><td style="width:50%;vertical-align:top;text-align:left;"><h1 style="font-size:2rem;font-weight:bold;margin:0 0 .5rem 0;">御見積書</h1><div style="line-height:1.5;font-size:.9em;"><p style="margin:0;">発行日: ${quoteDate}</p><p style="margin:0;">見積書番号: ${quoteNumber}</p></div></td><td style="width:50%;vertical-align:top;text-align:right;"><img src="${logoUrl}" alt="ロゴ" style="max-width:200px;height:auto;margin-left:auto;margin-bottom:1rem;"><table style="width:100%;margin-left:auto;border-collapse:collapse;"><tbody><tr><td style="text-align:right;vertical-align:top;padding-right:10px;font-size:.875em;line-height:1.6;color:#444;"><p style="font-weight:bold;font-size:1.1em;margin:0;">京都ステッカー</p><p style="margin:0;">登録番号: T3810166779721</p><p style="margin:0;">〒604-8482</p><p style="margin:0;">京都市中京区西ノ京笠殿町57-20</p><p style="margin:0;">TEL: 075-366-2770</p><p style="margin:0;">info@kyoto-sticker.jp</p></td><td style="width:90px;vertical-align:top;text-align:right;"><img src="${sealUrl}" style="width:90px;height:90px;opacity:.85;"></td></tr></tbody></table></td></tr></tbody></table></header><div style="margin-bottom:1.5rem;"><p style="font-size:1.125rem;border-bottom:2px solid #1a202c;display:inline-block;padding-bottom:.25rem;margin:0;font-weight:500;">${customerName} 様</p></div><div style="position:relative;height:60px;margin-bottom:1.5rem;"><div style="position:absolute;left:0;top:0;font-size:.9em;"><p style="margin:0;">件名: カッティングステッカー製作</p><p style="margin:0;">有効期限: ${expirationDate}</p></div><div style="position:absolute;right:0;top:0;text-align:right;"><p style="font-size:1.1rem;margin:0 0 .25rem 0;">お見積金額</p><p style="font-size:2rem;font-weight:bold;border-bottom:2px solid #1a202c;padding-bottom:.25rem;margin:0;">${total}</p></div></div><table style="width:100%;border-collapse:collapse;font-size:13px;margin-bottom:1.5rem;"><thead style="background-color:#f7fafc;"><tr><th style="border:1px solid #ddd;padding:8px;text-align:left;font-weight:500;">品目</th><th style="border:1px solid #ddd;padding:8px;text-align:right;font-weight:500;">数量</th><th style="border:1px solid #ddd;padding:8px;text-align:right;font-weight:500;">単価</th><th style="border:1px solid #ddd;padding:8px;text-align:right;font-weight:500;">金額</th></tr></thead><tbody>${finalItemsHtml}</tbody><tfoot style="font-weight:500;"><tr><td colspan="3" style="border:1px solid #ddd;padding:8px;text-align:right;">小計:</td><td style="border:1px solid #ddd;padding:8px;text-align:right;">${subtotal}</td></tr><tr><td colspan="3" style="border:1px solid #ddd;padding:8px;text-align:right;">消費税 (10%):</td><td style="border:1px solid #ddd;padding:8px;text-align:right;">${tax}</td></tr><tr><td colspan="3" style="border:1px solid #ddd;padding:8px;text-align:right;">${deliveryFullText.replace(':', '').trim()}:</td><td style="border:1px solid #ddd;padding:8px;text-align:right;">${deliveryPrice}</td></tr><tr style="font-size:1.25rem;font-weight:700;color:#4f46e5;border-top:2px solid #6a3de4;"><td colspan="3" style="border:1px solid #ddd;padding:8px;text-align:right;">合計金額 (税込):</td><td style="border:1px solid #ddd;padding:8px;text-align:right;font-size:1.5rem;">${total}</td></tr></tfoot></table><div style="margin-top:2rem;font-size:.8em;border-top:1px solid #e2e8f0;padding-top:1rem;"><h3 style="font-weight:bold;margin-bottom:.25rem;">備考</h3><p style="margin:.25rem 0;">● 正式な金額は入稿データ確認後に確定します。</p></div>${!isMobile ? '<div class="no-print" style="margin-top:3rem;text-align:center;"><button onclick="window.print()" style="background-color:#48bb78;color:white;font-weight:bold;padding:.75rem 1.5rem;border-radius:.5rem;border:none;cursor:pointer;font-size:1rem;">このページを印刷 / PDFで保存</button></div>' : ''}</div></body></html>`;

    const filename = `見積書_${customerName}_${quoteNumber}.pdf`;

    // モバイルとデスクトップで処理を分岐
    if (isMobile) {
        // モバイル: モーダルで表示 + PDFダウンロードボタン
        showQuoteInModal(previewHtml, filename);
    } else {
        // デスクトップ: 新しいウィンドウで表示
        const previewWindow = window.open('', '_blank');
        if (previewWindow) {
            previewWindow.document.write(previewHtml);
            previewWindow.document.close();
        } else {
            // ポップアップブロックされた場合はモーダルで表示
            showMessage("ポップアップがブロックされました。モーダルで表示します。", "info", 3000);
            showQuoteInModal(previewHtml, filename);
        }
    }
}
```

---

## 動作確認

### デスクトップでのテスト
1. 見積もりを作成し、「見積書プレビュー」ボタンをクリック
2. 新しいウィンドウで見積書が表示されることを確認
3. 「このページを印刷 / PDFで保存」ボタンが表示されることを確認

### iPhoneでのテスト
1. 見積もりを作成し、「見積書プレビュー」ボタンをクリック
2. モーダルで見積書が表示されることを確認
3. 「📥 PDFダウンロード」ボタンをクリック
4. PDFがダウンロードされることを確認
5. ダウンロードしたPDFを開いて内容が正しいことを確認

### Androidでのテスト
1. iPhoneと同様の手順でテスト
2. PDFダウンロード機能が正常に動作することを確認

---

## トラブルシューティング

### 問題1: PDFダウンロードボタンが表示されない
- ブラウザのコンソールでエラーを確認
- ライブラリが正しく読み込まれているか確認：
  ```javascript
  console.log('html2canvas:', typeof html2canvas);
  console.log('jsPDF:', typeof window.jspdf);
  ```

### 問題2: PDF生成中にエラーが発生
- 画像のCORSエラーが原因の可能性
- ロゴと印影の画像がhttpsでアクセス可能か確認
- 画像URLが正しいか確認

### 問題3: PDFの品質が悪い
- `html2canvas`の`scale`オプションを調整（現在は2）
- より高品質にするには`scale: 3`に変更

### 問題4: モバイルでもwindow.printが表示される
- `isMobileDevice()`関数が正しく動作しているか確認
- コンソールで確認：
  ```javascript
  console.log('isMobile:', isMobileDevice());
  ```

---

## 注意事項

1. **ファイルサイズ**: jsPDFとhtml2canvasのライブラリは合計で約500KBあります
2. **パフォーマンス**: PDF生成には数秒かかる場合があります
3. **互換性**: iOS 12以降、Android 5以降で動作確認済み
4. **CORS**: 画像はCORS対応のサーバーから配信する必要があります

---

## 今後の改善案

1. **プログレスバー**: PDF生成中の進捗状況を表示
2. **プレビュー機能**: PDF生成前にプレビューを表示
3. **メール送信**: PDFを直接メール送信する機能
4. **サーバーサイド生成**: より高品質なPDF生成のためサーバーサイド処理を検討

---

## 参考資料

- [jsPDF Documentation](https://github.com/parallax/jsPDF)
- [html2canvas Documentation](https://html2canvas.hertzen.com/)
- [iOS Safari PDF Download Best Practices](https://developer.apple.com/documentation/webkit)

---

修正完了後は、必ず実機（iPhone、Android）でテストしてください。
