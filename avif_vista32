#ifndef _WIN32_WINNT
#define _WIN32_WINNT 0x0600
#endif

#include <windows.h>
#include <avif/avif.h>
#include <stdlib.h>
#include <string.h>

#define AVIF_VISTA32_MAX_DIM 16384

#ifdef __cplusplus
extern "C" {
#endif

__declspec(dllexport) int __stdcall DecodeAvifToPARGB(
    const unsigned char* data,
    size_t size,
    unsigned char** outBgra,
    int* outWidth,
    int* outHeight
) {
    avifDecoder* decoder = NULL;
    avifRGBImage rgb;
    avifResult res;
    int rgbInitialized = 0;
    size_t rowBytes = 0;
    size_t totalBytes = 0;
    unsigned char* dstBuf = NULL;
    int y = 0;

    if (!data || size == 0 || !outBgra || !outWidth || !outHeight) {
        return 0;
    }

    *outBgra = NULL;
    *outWidth = 0;
    *outHeight = 0;

    decoder = avifDecoderCreate();
    if (!decoder) {
        return 0;
    }

    /* Windows Vista 互換性・低オーバーヘッドのためシングルスレッド固定 */
    decoder->maxThreads = 1;
    decoder->ignoreExif = AVIF_TRUE;
    decoder->ignoreXMP = AVIF_TRUE;

    res = avifDecoderSetIOMemory(decoder, data, size);
    if (res != AVIF_RESULT_OK) {
        avifDecoderDestroy(decoder);
        return 0;
    }

    res = avifDecoderParse(decoder);
    if (res != AVIF_RESULT_OK) {
        avifDecoderDestroy(decoder);
        return 0;
    }

    res = avifDecoderNextImage(decoder);
    if (res != AVIF_RESULT_OK || !decoder->image) {
        avifDecoderDestroy(decoder);
        return 0;
    }

    if (decoder->image->width == 0 || decoder->image->height == 0 ||
        decoder->image->width > AVIF_VISTA32_MAX_DIM ||
        decoder->image->height > AVIF_VISTA32_MAX_DIM) {
        avifDecoderDestroy(decoder);
        return 0;
    }

    memset(&rgb, 0, sizeof(rgb));
    avifRGBImageSetDefaults(&rgb, decoder->image);
    rgb.format = AVIF_RGB_FORMAT_BGRA;
    rgb.depth = 8;
    rgb.alphaPremultiplied = AVIF_TRUE;
    rgb.chromaUpsampling = AVIF_CHROMA_UPSAMPLING_AUTOMATIC;

    if (avifRGBImageAllocatePixels(&rgb) != AVIF_RESULT_OK) {
        avifDecoderDestroy(decoder);
        return 0;
    }
    rgbInitialized = 1;

    res = avifImageYUVToRGB(decoder->image, &rgb);
    if (res != AVIF_RESULT_OK || !rgb.pixels || rgb.rowBytes == 0) {
        avifRGBImageFreePixels(&rgb);
        avifDecoderDestroy(decoder);
        return 0;
    }

    rowBytes = (size_t)rgb.width * 4u;
    totalBytes = rowBytes * (size_t)rgb.height;
    if (totalBytes == 0 || (size_t)rgb.height > (SIZE_MAX / rowBytes)) {
        avifRGBImageFreePixels(&rgb);
        avifDecoderDestroy(decoder);
        return 0;
    }

    dstBuf = (unsigned char*)malloc(totalBytes);
    if (!dstBuf) {
        avifRGBImageFreePixels(&rgb);
        avifDecoderDestroy(decoder);
        return 0;
    }

    for (y = 0; y < (int)rgb.height; ++y) {
        const unsigned char* srcRow = rgb.pixels + ((size_t)y * (size_t)rgb.rowBytes);
        unsigned char* dstRow = dstBuf + ((size_t)y * rowBytes);
        memcpy(dstRow, srcRow, rowBytes);
    }

    if (rgbInitialized) {
        avifRGBImageFreePixels(&rgb);
    }
    avifDecoderDestroy(decoder);

    *outBgra = dstBuf;
    *outWidth = (int)rgb.width;
    *outHeight = (int)rgb.height;
    return 1;
}

__declspec(dllexport) void __stdcall FreeImageBuffer(unsigned char* buf) {
    if (buf) {
        free(buf);
    }
}

#ifdef __cplusplus
}
#endif
