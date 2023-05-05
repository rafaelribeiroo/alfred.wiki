A maioria de serviços web que fornecem edição de vídeo tem um limite de armazenamento interno, nestes casos, utilize o `ffmpeg`.

`ffmpeg -i file.mkv -vcodec copy -acodec copy -ss HH:MM:SS -to HH:MM:SS file_cutted.mkv`


Como alterar o áudio do arquivo no arquivo de corte

`ffmpeg -i file.mkv -c:v libx264 -c:a ac3 -crf 20 -map 0:v:0 -map 0:a:1 -vcodec copy -acodec copy -ss HH:MM:SS -to HH:MM:SS file.mkv`
