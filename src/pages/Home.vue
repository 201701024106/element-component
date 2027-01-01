<template>
    <div class="pdf-page">
        <div class="pdf-toolbar">
            <div class="pdf-title">
                <el-icon-document />
                <span>{{ fileName }}</span>
            </div>
            <div class="pdf-actions">
                <el-button size="small" @click="openInNewTab">
                    <el-icon-view class="action-icon" />
                    新窗口打开
                </el-button>
                <el-button size="small" type="primary" @click="downloadPdf">
                    <el-icon-download class="action-icon" />
                    下载
                </el-button>
            </div>
        </div>
        <iframe class="pdf-frame" :src="pdfUrl" :title="fileName">
            当前浏览器无法内嵌预览 PDF，请点击右上角「新窗口打开」或「下载」查看。
        </iframe>
    </div>
</template>

<script setup lang="ts">
const fileName = '王东升简历面试前端工程师.pdf'
// public 目录下的文件会随 base 一起发布，中文文件名需要编码
const pdfUrl = `${import.meta.env.BASE_URL}${encodeURIComponent(fileName)}`

const openInNewTab = () => {
    window.open(pdfUrl, '_blank', 'noopener,noreferrer')
}

const downloadPdf = () => {
    const link = document.createElement('a')
    link.href = pdfUrl
    link.download = fileName
    document.body.appendChild(link)
    link.click()
    link.remove()
}
</script>

<style scoped lang="scss">
.pdf-page {
    // 减去 el-header 60px 和 el-main 上下 padding 40px
    height: calc(100vh - 102px);
    min-height: 400px;
    display: flex;
    flex-direction: column;
    background: #fff;
    border: 1px solid #ebeef5;
    border-radius: 4px;
    overflow: hidden;
}

.pdf-toolbar {
    height: 48px;
    flex-shrink: 0;
    padding: 0 16px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid #ebeef5;
    background: #fafafa;
}

.pdf-title {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 14px;
    font-weight: 500;
    color: #303133;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}

.pdf-actions {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-shrink: 0;
}

.action-icon {
    margin-right: 4px;
}

.pdf-frame {
    flex: 1;
    width: 100%;
    border: none;
}
</style>
