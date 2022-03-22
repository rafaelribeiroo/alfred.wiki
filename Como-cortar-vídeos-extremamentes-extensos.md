A maioria de serviços web que fornecem edição de vídeo tem um limite de armazenamento interno, nestes casos, utilize o `ffmpeg`.

`ffmpeg -i file.mkv -vcodec copy -acodec copy -ss HH:MM:SS -to HH:MM:SS file_cutted.mkv`