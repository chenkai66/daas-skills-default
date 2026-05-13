---
name: oss-media_processing
description: |
  This troubleshooting guide covers common issues encountered when using Object Storage Service (OSS) Media Processing, particularly focusing on LiveChannel and stream ingest scenarios. It addresses problems such as failed RTMP ingest, missing or malformed M3U8 playlists, incorrect fragment durations, and authentication errors during live streaming. The guide provides actionable steps to diagnose, resolve, and verify fixes for these issues based on documented best practices and known error patterns.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,streaming,VOD,playlist,RTMP,live,ingest,常见问题,solve,resolve,why,how to fix,media processing,LiveChannel,M3U8,TS files
---

# Object Storage Service 媒体处理 (Media Processing) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| RTMP 推流失败 (RTMP Ingest Failure) | FFmpeg returns `Connection refused` or `Handshake failed` | High | Verify RTMP URL format, signature validity, and network connectivity |
| M3U8 播放列表未生成 (M3U8 Playlist Not Generated) | No `playlist.m3u8` file appears in OSS bucket after successful ingest | Medium | Ensure `playlistName` parameter is included in RTMP URL |
| TS 分片缺失或播放异常 (Missing or Corrupted TS Segments) | Player fails to load segments; M3U8 references non-existent `.ts` files | Medium | Check `FragDuration` and `FragCount` settings; validate source stream stability |

## 问题详解 (Problem Details)

### Problem 1: RTMP 推流失败 (RTMP Ingest Failure)

**症状 (Symptoms)**
- Error message: `Connection refused` or `Handshake failed` from FFmpeg
- Behavior: FFmpeg exits immediately without uploading any data
- Context: Occurs when initiating a live stream to an OSS LiveChannel endpoint

**原因 (Root Cause)**
- The RTMP URL may be malformed, expired, or missing required query parameters (e.g., `Expires`, `OSSAccessKeyId`, `Signature`)
- Network restrictions (firewall, VPC routing) may block access to the OSS RTMP endpoint
- The LiveChannel may not exist or may be in an inactive state

**解决方案 (Solution)**
1. Confirm the LiveChannel exists by listing channels via OSS API or console
2. Regenerate a valid signed RTMP URL with correct expiration time (must be in the future)
3. Ensure all special characters in the URL (especially `&`) are properly escaped or the entire URL is quoted in shell commands
4. Test connectivity to the RTMP endpoint using `telnet` or `nc`:
   ```bash
   telnet xxx.oss-cn-beijing.aliyuncs.com 1935
   ```
5. Use the correctly quoted FFmpeg command:
   ```bash
   ffmpeg -re -i input.aac -acodec aac -strict -2 -f flv "rtmp://xxx.oss-cn-beijing.aliyuncs.com/live/test_1000?Expires=1540458859&OSSAccessKeyId=LTAlujianb****&Signature=qwh31xQsanmao6ygCFJgo****%3D&playlistName=playlist.m3u8"
   ```

**验证 (Verification)**
- FFmpeg should show continuous frame encoding and no immediate exit
- New `.ts` files and `playlist.m3u8` should appear in the OSS bucket within seconds
- Use `ossutil ls oss://bucket-name/live/` to confirm file creation

### Problem 2: M3U8 播放列表未生成 (M3U8 Playlist Not Generated)

**症状 (Symptoms)**
- `.ts` segment files are created in OSS, but `playlist.m3u8` is missing
- Players cannot initialize playback due to missing manifest

**原因 (Root Cause)**
- The `playlistName` query parameter was omitted from the RTMP ingest URL
- Without this parameter, OSS does not generate the HLS playlist file

**解决方案 (Solution)**
1. Always include `&playlistName=your_playlist.m3u8` in the signed RTMP URL
2. Ensure the playlist name ends with `.m3u8`
3. Re-push the stream with the corrected URL:
   ```bash
   ffmpeg -re -i input.mp4 -c copy -f flv "rtmp://bucket.oss-region.aliyuncs.com/live/channel_name?Expires=...&OSSAccessKeyId=...&Signature=...&playlistName=live.m3u8"
   ```

**验证 (Verification)**
- After 5–10 seconds of streaming, check the LiveChannel directory in OSS
- Confirm both `.ts` files and `live.m3u8` exist
- Download the M3U8 file and verify it contains valid segment references

### Problem 3: TS 分片缺失或播放异常 (Missing or Corrupted TS Segments)

**症状 (Symptoms)**
- M3U8 file exists but references `.ts` files that return 404
- Video player stalls or shows broken playback
- FFmpeg logs show intermittent disconnects or encoding errors

**原因 (Root Cause)**
- Unstable source stream (network jitter, encoder crashes) causes incomplete fragments
- `FragDuration` too short leads to excessive fragment count; `FragCount` too low causes early cleanup
- Default fragment settings may not match player buffer requirements

**解决方案 (Solution)**
1. Adjust fragment settings via LiveChannel configuration (if supported) or ensure stable input stream
2. Use a consistent and reliable input source (local file preferred over unstable network stream during testing)
3. Monitor stream health using OSS metrics or logs
4. If using custom fragment logic, ensure `FragDuration` ≥ 2 seconds and `FragCount` ≥ 3 for basic HLS compatibility

**验证 (Verification)**
- Play the stream using a standard HLS player (e.g., VLC, Safari)
- Observe continuous playback without gaps
- Compare M3U8 contents with actual `.ts` files in OSS—every referenced segment must exist

## 常见问题 (FAQ)

**Q: How do I generate a valid signed RTMP URL for LiveChannel ingest?**  
A: Construct the base URL as `rtmp://<bucket>.<region>.aliyuncs.com/live/<channel>?Expires=<timestamp>&OSSAccessKeyId=<id>&Signature=<sig>&playlistName=<name>.m3u8`. The signature must be HMAC-SHA1 of the canonical string, URL-encoded, and the expiration timestamp must be in Unix epoch seconds and in the future.

**Q: Why does my M3U8 file disappear after stopping the stream?**  
A: By design, OSS LiveChannel deletes the M3U8 playlist when the stream ends unless you explicitly finalize the channel using the `PostVodPlaylist` API. To preserve the playlist for VOD, call this API before stopping the ingest.

**Q: Can I use HTTPS or other protocols besides RTMP for live ingest?**  
A: No. OSS LiveChannel only supports RTMP for live stream ingest. HLS (HTTP-based) is used for playback, not ingestion.

**Q: What permissions are required to push a stream to LiveChannel?**  
A: The RAM user or role must have `oss:PostVodPlaylist` and `oss:PutLiveChannel` permissions on the target bucket. The signed URL already embeds authentication, but the underlying credentials must have sufficient privileges.

**Q: How can I debug stream ingest issues without FFmpeg?**  
A: Use `obs-cli` or `ossutil` to inspect LiveChannel status, list objects in the channel directory, and verify playlist existence. You can also enable OSS access logging to trace RTMP connection attempts.