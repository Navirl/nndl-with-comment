# nndl-with-comment
Download niconico with ass

(Used claude in code writing)

## Usage

First, install python and `git clone --recurse-submodules https://github.com/Navirl/nndl-with-comment.git`

```
python nndl_with_comment.py NICOURL

Download niconico with ass.

--location, -l PATH    Decide workdir contained nicodanmaku2ass, nicojson2xml and yt-dlpjson2nicojson.
                       default, location of nndl_with_comment.py.

--skip-download, -s    Download only comments. （skip video）

--format, -f FORMAT    Video quality (format) passed to yt-dlp -f. e.g. bestvideo+bestaudio

--concurrent-fragments, -N N
                       Number of fragments downloaded concurrently, passed to yt-dlp -N.
                       Effective for HLS/DASH (niconico uses HLS). e.g. 4


python convert_json_to_ass.py PATH

Convert json in PATH to ass.

--location, -l PATH    Decide workdir contained nicodanmaku2ass, nicojson2xml and yt-dlpjson2nicojson.
                       default, location of convert_json_to_ass.py.

```

