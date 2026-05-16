### ---

**Compile VIM for QNX8.0** 

\# 1\. download vim  
git clone [https://github.com/vim/vim.git](https://github.com/vim/vim.git)  
cd vim

\# 2\. set environment variables  
export CC="qcc"  
export LD="qcc"  
export CFLAGS="-Vgcc\_ntoaarch64le \-O2 \-U\_\_QNX\_\_"  
export LDFLAGS="-Vgcc\_ntoaarch64le"

\# 3\. configurations and build  
./configure \--host=aarch64-unknown-nto-qnx8.0.0 \\  
            \--cache-file=qnx\_rpi5.cache \\  
            \--disable-gui \\  
            \--with-tlib=ncurses \\  
            \--prefix=/home/jhe/vim\_qnx

\# 3\. Insert a Dummy-Methode in main.c , change directory to **vim/src**  
cd vim/src  
echo "void qnx\_init(void) {}" \>\> main.c

\# 4\. compile  
make  
make install

