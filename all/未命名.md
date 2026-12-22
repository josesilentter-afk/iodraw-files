```mermaid
flowchart TD
    subgraph SOC["SOC 系统"]
        subgraph MCU["MCU 核心与控制"]
            CPU["CPU 处理器核<br/>ARM / RISC-V"]
            NVIC["中断控制器<br/>NVIC / INTC"]
            DEBUG["调试模块<br/>JTAG / SWD"]
        end

        subgraph Memory["存储器子系统"]
            Flash["片上 Flash<br/>代码存储"]
            SRAM["片上 SRAM<br/>数据存储"]
            Cache["高速缓存<br/>Cache"]
        end

        subgraph Bus["总线与互联"]
            Matrix["系统总线矩阵<br/>AHB / APB Matrix"]
            DMA["直接内存访问<br/>DMA Controller"]
        end

        subgraph Peripherals["外设接口"]
            subgraph Comm["通信接口"]
                UART["UART"]
                SPI["SPI"]
                I2C["I2C"]
                USB["USB"]
                ETH["以太网 MAC"]
            end

            subgraph Analog["模拟外设"]
                ADC["ADC"]
                DAC["DAC"]
                CMP["模拟比较器"]
            end

            subgraph Timers["定时器与控制"]
                GPT["通用定时器"]
                PWM["高级 PWM"]
                WDG["看门狗"]
            end
        end

        subgraph Power["电源与时钟管理"]
            RCC["时钟与复位<br/>RCC"]
            PMU["电源管理单元<br/>PMU / LDO"]
        end
    end

    %% 核心与总线连接
    CPU --> Matrix

```