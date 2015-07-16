/**
 *Redis proxy -Redis Protocol 分析
 *
 */
package main

import (
	"bufio"
	"bytes"
	"flag"
	"fmt"
	"net"
	"strconv"
)

var ipaddr, bindPort string

func main() {
	flag.Parse()

	if len(flag.Args()) < 2 {
		fmt.Println("Usage:proxy ip:port bindport")
		fmt.Println("      ip  		- dest redis  ip")
		fmt.Println("      port		- dest redis port")
		fmt.Println("      bindport - local port")
		ipaddr = "192.168.42.11:6379"
		bindPort = ":9090"
	} else {
		ipaddr = flag.Arg(0)
		bindPort = ":" + flag.Arg(1)
	}

	startServer()
}

/**
* 获取代理的redis连接.
 */
func getRedisClient() (conn *net.TCPConn) {

	var tcpAddr *net.TCPAddr //server ip address

	var err error

	if tcpAddr, err = net.ResolveTCPAddr("tcp", ipaddr); err != nil {
		fmt.Println("resolve address error.", err)
		return nil
	}

	if conn, err = net.DialTCP("tcp", nil, tcpAddr); err != nil {
		fmt.Println("connection server  error.", err)
		return nil
	}

	return conn

}

/**
* 启动代理服务
 */
func startServer() {

	var tcpAddr *net.TCPAddr
	var listen *net.TCPListener
	var conn net.Conn
	var err error

	if tcpAddr, err = net.ResolveTCPAddr("tcp", bindPort); err != nil {
		fmt.Println("resolve address error.")
		return
	}

	if listen, err = net.ListenTCP("tcp", tcpAddr); err != nil {
		fmt.Println("bind 9090 port error.")
		return
	}

	fmt.Println("server started.")

	for {
		if conn, err = listen.Accept(); err == nil {
			go process(conn)
		}
	}

}

/**
* 处理代理请求
 */
func process(con net.Conn) {
	redisConn := getRedisClient()
	inReader := bufio.NewReader(con)
	outReader := bufio.NewReader(redisConn)
	var cmdbuf bytes.Buffer

	for {
		if line, err := inReader.ReadBytes('\n'); err == nil {
			cmdbuf.Write(line)
			if line[0] == '*' {
				tmp := string(line[1])
				row, _ := strconv.Atoi(tmp)
				for i := 0; i < row*2; i++ {
					line, err = inReader.ReadBytes('\n')
					cmdbuf.Write(line)
				}
			}
			fmt.Println("=======Request=========")
			fmt.Println(string(cmdbuf.Bytes()), cmdbuf.Bytes())

			if _, nerr := redisConn.Write(cmdbuf.Bytes()); nerr != nil {
				fmt.Println("process redis error:", nerr)
				break
			}

			cmdbuf.Reset()

			if temp, rerr := outReader.ReadBytes('\n'); rerr == nil {
				cmdbuf.Write(temp)
				fmt.Println(string(temp), temp)

				if temp[0] == '*' {
					temp = temp[1 : len(temp)-2]
					tmp := string(temp)
					row, _ := strconv.Atoi(tmp)

					for i := 0; i < row*2; i++ {
						temp, err = outReader.ReadBytes('\n')
						cmdbuf.Write(temp)
					}
				} else if temp[0] == '$' {
					temp = temp[1 : len(temp)-2]
					tmp, _ := strconv.Atoi(string(temp))
					size := cmdbuf.Len() + tmp + 2

					for {
						if temp, err = outReader.ReadBytes('\n'); err == nil {
							cmdbuf.Write(temp)
							fmt.Println(string(temp), temp)
							if size == cmdbuf.Len() {
								break
							}

						} else {
							fmt.Println("read redis error:", rerr)
							break
						}
					}

				}

				fmt.Println("=======Response=========")
				fmt.Println(string(cmdbuf.Bytes()), cmdbuf.Bytes())
				con.Write(cmdbuf.Bytes())
			} else {
				fmt.Println("process redis error:", rerr)
				break
			}
			cmdbuf.Reset()

		} else {
			fmt.Println("process redis error:", err)
			break
		}

	}

}
