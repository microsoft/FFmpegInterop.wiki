## Opening A Local Media File

``` cpp
using namespace FFmpegInterop;

// readStream is IRandomAccessStream^
FFmpegInteropMSS^ FFmpegMSS = FFmpegInteropMSS::CreateFFmpegInteropMSSFromStream(readStream, false, false);
if (FFmpegMSS != nullptr)
{
	MediaStreamSource^ mss = FFmpegMSS->GetMediaStreamSource();

	if (mss)
	{
		// Pass MediaStreamSource to Media Element XAML element named mediaElement
		mediaElement->SetMediaStreamSource(mss);
	}
}
```

## Opening Media From A URI

``` cpp
using namespace FFmpegInterop;

// uri is String^
FFmpegInteropMSS^ FFmpegMSS = FFmpegInteropMSS::CreateFFmpegInteropMSSFromUri(uri, false, false);
if (FFmpegMSS != nullptr)
{
	MediaStreamSource^ mss = FFmpegMSS->GetMediaStreamSource();

	if (mss)
	{
		// Pass MediaStreamSource to Media Element XAML element named mediaElement
		mediaElement->SetMediaStreamSource(mss);
	}
}
```

## Opening An RTSP Stream Using TCP
``` cpp
using namespace FFmpegInterop;

// Set FFmpeg specific options. List of options can be found in https://www.ffmpeg.org/ffmpeg-protocols.html
PropertySet^ options = ref new PropertySet();

// Below are some sample options that you can set to configure RTSP streaming
options->Insert("rtsp_flags", "prefer_tcp");
options->Insert("stimeout", 100000);

FFmpegInteropMSS^ FFmpegMSS = FFmpegInteropMSS::CreateFFmpegInteropMSSFromUri(uri, false, false, options);
if (FFmpegMSS != nullptr)
{
	MediaStreamSource^ mss = FFmpegMSS->GetMediaStreamSource();
	if (mss)
	{
		// Pass MediaStreamSource to Media Element XAML element called mediaElement
		// Media Element RealTimePlayback property can also be set when it is a live stream
		mediaElement->SetMediaStreamSource(mss);
	}
}
```

More RTSP (Real-Time Streaming Protocol) options can be found in https://www.ffmpeg.org/ffmpeg-protocols.html#rtsp