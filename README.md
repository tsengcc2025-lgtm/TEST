# TEST
 <!--記得改檔名-->
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="Web_File_AR_Automation_OPI_Automation_OPI" %>
<%@ Register Assembly="AjaxControlToolkit" Namespace="AjaxControlToolkit" TagPrefix="asp" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
    <title>Array Automation OPI</title>
    <link rel="icon" href="img/AUO_Logo.ico" type="image/x-icon" />
    <link rel="shortcut icon" href="img/AUO_Logo.ico" type="image/x-icon" />
    <link rel="Stylesheet" href="css/Base.css" />
    <link rel="Stylesheet" href="css/Switch.css" />
    <link rel="Stylesheet" href="css/Google_Icon.css" />
    <link rel="stylesheet" type="text/css" href="css/flick/jquery-ui.css" />
    <script type="text/javascript" src="script/Base.js"></script>
    <script type="text/javascript" src="script/highcharts.js"></script>
    <script type="text/javascript" src="script/exporting.js"></script>
    <script type="text/javascript" src="script/1.9.1/jquery.min.js"></script>
    <script type="text/javascript" src="script/1.9.1/jquery-ui.js"></script>

    <link href="css/datatables.min.css" rel="stylesheet"> 
    <script src="script/datatables.min.js"></script>

    <script type="text/javascript">
        $(document).tooltip({ content: function () { return $(this).prop('title') } });

        // 2024_08_15  整合停機清單 套用 JS Datatable
        function ECC_INT_Stop_List_Initial() {
            $("#table_ECC_INT_Stop").DataTable({
                "autoWidth": false,
                "scrollCollapse": true,
                "scrollY": "48vh",
                "scrollX": true,
                "paging": false,
                "searching": false,
                "info": false
            });
        }
    </script>

    <style>
        #form1{
            position:fixed;
            top:0px;
            left:0px;
            width:100%;
            height:100%;
            /*height:1080px;/*FOR 開發，頁腳會不見 改回100%就沒事*/
            overflow-x: hidden;
            font-size:small;
            font-family:'Mabry Pro', 微軟正黑體;
        } 
        /* tab 樣式 201210新增 */
        .tab-title li a {
            display: flex;
            align-items: center;
            justify-content: center;
            height: 40px; /* 固定高度*/
            line-height: 1.2;
            text-align: center;
            white-space: normal; /* 允許換行 */
            word-break: break-word;
        }
        .radio-left {
            text-align: left !important;
            display: block;
        }
        .radio-left td {
            text-align: left !important;

        }
        .table_Nav td {
            vertical-align: top;
            text-align: left;
        }

    </style>
</head>
<body onload="Body_Load_Event();">
    <form id="form1" runat="server" ><%--onSubmit="return WS_Submit_Send_Check();"--%>

        <asp:ScriptManager ID="ScriptManager1" runat="server"></asp:ScriptManager>
        
        <!--AUO LOGO-->
        <%--<div style="position: absolute;top:7%;left:2.5%; z-index:998; text-align:center;"><img alt="AUO_LOGO" src="img/2022_AUO_Logo.png" style="width:150px;"/></div>--%>

        <!-- Login User Information -->
        <div style="position:absolute;top:1%;right:2.5%; z-index:998; text-align:center;">
            <table cellpadding="4px" style="border:0px;">
                <tr><td style="border:0px;width: 80px">自動刷新<div id ="div_show_auto_refresh_countdown"></div></td><td style="border:0px;"><asp:Image ID="Image_LoginUser" runat="server" Width="20px" style="border-radius: 5px;" /></td><td style="border:0px;"><asp:Label ID="Label_Dept" runat="server" Text=""></asp:Label></td><td style="border:0px;">/</td><td style="border:0px;"><asp:Label ID="Label_ID" runat="server" Text=""></asp:Label></td><td style="border:0px;">/</td><td style="border:0px;"><asp:Label ID="Label_User" runat="server" Text=""></asp:Label></td><td style="border:0px;">/</td><td style="border:0px;"><asp:Label ID="Label_Tel" runat="server" Text=""></asp:Label></td><td style="border:0px;"><asp:ImageButton ID="ImageButton_Logout" runat="server" ToolTip="登出" onclick="ImageButton_Logout_Click" ImageUrl="img/LOGOUT.png" Width="20px" /></td><td style="border:0px;width: 80px">自動登出<div id ="div_show_auto_logout_countdown"></div></td><td><a href="#" onclick="onclick_web_click_statistic()">點擊率</a></td></tr>
            </table>
        </div>

        <!-- 自動登出 -->
        <asp:Timer ID="Timer_Auto_Logout" runat="server" ontick="Timer_Auto_Logout_Tick" Interval="43200000"></asp:Timer>
        <!-- 自動刷新 -->
        <asp:Timer ID="Timer_Page_Auto_Refresh" runat="server" ontick="Timer_Page_Auto_Refresh_Tick" Interval="14400000"></asp:Timer>
        
        <asp:UpdatePanel ID="UpdatePanel_Main" runat="server" UpdateMode="Conditional" ChildrenAsTriggers="False">
            <ContentTemplate>
                
                <div style="margin:1% 1% 1% 1% ;">
                    <!-- 模擬 Excel 各個 Sheet 分頁 -->
                    <div id="tab-demo" style=" width:100%; margin:auto;">
                        <ul class="tab-title">
                            <li onclick="Selector_Click('tab_Release_Hold')"><a href="#" onclick="Selector_Click('tab_Release_Hold')" style="font-size:small;">Release Hold</a></li>

                            <li onclick="Selector_Click('tab_Lot_Hold_And_Future_Hold_And_Change_Lot_Priority')"><a href="#" onclick="Selector_Click('tab_Lot_Hold_And_Future_Hold_And_Change_Lot_Priority')" style="font-size:small; text-align:center;">Lot Hold / Future Hold <br /> Change Lot Priority</a></li>

                            <li onclick="Selector_Click('tab_Rework')"><a href="#" onclick="Selector_Click('tab_Rework')" style="font-size:small;">Rework</a></li>
                            <li onclick="Selector_Click('tab_Model_Change')"><a href="#" onclick="Selector_Click('tab_Model_Change')" style="font-size:small;">Model Change</a></li>                            
                            <li onclick="Selector_Click('tab_Quit_Sampling')"><a href="#" onclick="Selector_Click('tab_Quit_Sampling')" style="font-size:small;">Quit Sampling</a></li>
                            <li onclick="Selector_Click('tab_Eqp_Capability_Change')"><a href="#" onclick="Selector_Click('tab_Eqp_Capability_Change')" style="font-size:small;">Eqp Capability Change</a></li>
                            <li onclick="Selector_Click('tab_Eqp_Status_Change')"><a href="#" onclick="Selector_Click('tab_Eqp_Status_Change')" style="font-size:small;">Eqp Status Change</a></li><!--251210 新增-->
                            <li onclick="Selector_Click('tab_Batch_In_Out')"><a href="#" onclick="Selector_Click('tab_Batch_In_Out')" style="font-size:small;">Batch In/Out</a></li>
                            <%=div_MC_For_Test_Tab_InnerHTML %>
                            <li onclick="Selector_Click('tab_Advance_Function')"><a href="#" onclick="Selector_Click('tab_Advance_Function')" style="font-size:small;">進階功能</a></li>
                            <li onclick="Selector_Click('tab_History')"><a href="#" onclick="Selector_Click('tab_History')" style="font-size:small;">History</a></li>                            
                            <li onclick="Selector_Click('tab_Auto_Job')"><a href="#" onclick="Selector_Click('tab_Auto_Job')" style="font-size:small;">Auto Job</a></li>
                            <%--<li onclick="Selector_Click('tab_KPI')"><a href="#" onclick="Selector_Click('tab_KPI')" style="font-size:small;">Dashboard</a></li>--%>
                            
                        </ul>
                            
                        <!-- 各 Sheet 內容 -->

                        <!-- ★★ Release Hold ★★ -->
                        <div id="tab_Release_Hold" class="tab-inner" style=" margin:auto;">
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Select Pool</div>
                                <div class="div_Card_2_Body">
                                    <asp:UpdatePanel ID="UpdatePanel_Release_Hold_Pool" runat="server" UpdateMode="Conditional">
                                        <ContentTemplate>
                                            <!-- 搜尋導航欄 -->
                                            <div id="div_Release_Hold_Nav" style="height:85px;">
                                                <table cellpadding="4px" class="table_Nav">
                                                    <tr>
                                                        <th>Hold User</th>
                                                        <th><asp:DropDownList ID="DropDownList_RLS_HT" runat="server" CssClass="dropdownlist" OnSelectedIndexChanged="DropDownList_RLS_HT_SelectedIndexChanged" AutoPostBack="True"><asp:ListItem>ALL</asp:ListItem><asp:ListItem>SYSTEM</asp:ListItem><asp:ListItem>PERSON</asp:ListItem></asp:DropDownList></th>
                                                        <th>Hold Cate</th>
                                                        <th><asp:DropDownList ID="DropDownList_RLS_HC" runat="server" CssClass="dropdownlist" AutoPostBack="True" OnSelectedIndexChanged="DropDownList_RLS_HC_SelectedIndexChanged"></asp:DropDownList></th>
                                                        <th>Department</th>
                                                        <th><asp:DropDownList ID="DropDownList_RLS_DEPT" runat="server" CssClass="dropdownlist" AutoPostBack="True" OnSelectedIndexChanged="DropDownList_RLS_DEPT_SelectedIndexChanged"></asp:DropDownList></th>
                                                        <th>OP SEQ</th>
                                                        <th><asp:TextBox ID="TextBox_RLS_OPSEQ" runat="server" title="請輸入站點四碼數字。不填寫即為全部。" CssClass="TextBox_Under" AutoPostBack="True" onClick="textbox_Onclick_Clear('TextBox_RLS_OPSEQ')" OnTextChanged="Button_RLS_Query_Click"></asp:TextBox></th>
                                                        <th>Lot Type</th>
                                                        <th><asp:DropDownList ID="DropDownList_RLS_LT" runat="server" CssClass="dropdownlist" AutoPostBack="True" OnSelectedIndexChanged="DropDownList_RLS_LT_SelectedIndexChanged"><asp:ListItem>ALL</asp:ListItem><asp:ListItem Selected>PROD&ENG</asp:ListItem><asp:ListItem>PROD</asp:ListItem><asp:ListItem>ENG</asp:ListItem><asp:ListItem>MQC</asp:ListItem></asp:DropDownList></th>
                                                        <th rowspan="2"><asp:Button ID="Button_RLS_Query" runat="server" Text="Query" CssClass="button" style="width:50px;height:50px;" OnClick="Button_RLS_Query_Click" /></th>
                                                        <th rowspan="2"> 
                                                            <asp:UpdateProgress ID="UpdateProgress_RLS_Query" runat="server" AssociatedUpdatePanelID="UpdatePanel_Release_Hold_Pool" DisplayAfter="0">
                                                                <ProgressTemplate><asp:Image ID="Image_RLS_Searching" ImageUrl="img/LOADING.gif" Width="20px" runat="server" /></ProgressTemplate>
                                                            </asp:UpdateProgress>
                                                        </th>
                                                        <th rowspan="2">共 <asp:Label ID="Label_RLS_Query_Result" runat="server" Text=""></asp:Label> 筆</th>
                                                        <th rowspan="2">
                                                            <img alt="匯出 Excel" src="img/EXCEL.png" onmouseout="javascript:this.style.cursor='default';" onmouseover="javascript:this.style.cursor='pointer';" onclick="ExportExcel('HiddenField_RLS_RawData_For_Export_Excel','RLS')" style="width:22px;" />
                                                        </th>
                                                    </tr>
                                                    <tr>
                                                        <th>ABBR</th>
                                                        <th><asp:TextBox ID="TextBox_RLS_ABBR" runat="server" title="請輸入三碼ABBR。不填寫即為全部。" CssClass="TextBox_Under" AutoPostBack="True" OnTextChanged="TextBox_RLS_ABBR_TextChanged" ></asp:TextBox></th>
                                                        <th>Key Word</th>
                                                        <th colspan="7"><asp:TextBox ID="TextBox_RLS_KeyWord" runat="server" CssClass="TextBox_Under" Width="99%" AutoPostBack="True" OnTextChanged="Button_RLS_Query_Click"></asp:TextBox></th>
                                                    </tr>
                                                </table>
                                            </div>

                                            <!-- 內容主表 -->
                                            <div id="div_Release_Hold_Pool" style="border: 0.1px solid gray;min-height:500px;">
                                                <%=div_Release_Hold_Pool_InnerHTML %>
                                            </div>

                                            <asp:HiddenField ID="HiddenField_RLS_RawData_For_Export_Excel" runat="server" Value="" />

                                        </ContentTemplate>
                                        <Triggers>
                                            <asp:AsyncPostBackTrigger ControlID="Button_RLS_Query" />
                                            <asp:AsyncPostBackTrigger ControlID="DropDownList_RLS_HT" />
                                        </Triggers>
                                    </asp:UpdatePanel>
                                </div>
                            </div>
                            

                            <!-- 候選列表 -->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Candidate Pool</div>
                                <div class="div_Card_2_Body">
                                    <div>
                                        <table cellpadding="4px" class="table_Nav" style="margin: inherit;">
                                            <tr>
                                                <th><input type="text" id="textbox_RLS_ALL_BY_LOT" class="TextBox_Under" /><input type="button" value="整批+" onclick="Release_Hold_ALL_BY_LOT_Add_To_Candidate_Click()" class="button" /></th>
                                                <th>Release Hold 已選清單 / 共 : <asp:Label ID="lb_RLS_Candidate_Count" runat="server" Text="0"></asp:Label> 筆</th>
                                            </tr>
                                        </table>
                                        <div id="div_Release_Hold_Candidate" style="border: 0.1px solid gray;min-height:300px;" runat="server"></div>
                                    </div>
                                </div>
                            </div>

                            <!--WEB Service-->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Web Service 操作</div>
                                <div class="div_Card_2_Body">
                                    <table cellpadding="4px">
                                        <tr><th><label style="color:red; text-decoration:none;">*</label> Release Hold Note : </th><th><asp:TextBox ID="TextBox_RLS_Hold_Not" runat="server" CssClass="TextBox_Under" Width="300px"></asp:TextBox></th><th><input id="btn_RLS_HOLD" runat="server" type="submit" class="button" value="Submit" onclick="WS_Submit_Send_Check('RLS_HOLD')" /></th></tr>
                                    </table>
                                </div>
                            </div>

                            <asp:HiddenField ID="HiddenField_RLS_Candiate_InnerHTML" runat="server" OnValueChanged="HiddenField_RLS_Candiate_InnerHTML_ValueChanged" Value="" />
                            <asp:HiddenField ID="HiddenField_RLS_Comment" runat="server" Value="" />
                        </div>

                        <!-- ★★ Lot Hold And Future Hold And Change Lot Priority ★★ -->
                        <div id="tab_Lot_Hold_And_Future_Hold_And_Change_Lot_Priority" class="tab-inner" style=" margin:auto; display:none;">

                            <!-- 篩選列表 -->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Select Pool</div>
                                <div class="div_Card_2_Body">
                                    <asp:UpdatePanel ID="UpdatePanel_LH_FH_Pool" runat="server" UpdateMode="Conditional">
                                        <ContentTemplate>
                                            <!-- 搜尋導航欄 -->
                                            <div id="div_LH_FH_Nav" style="height:85px;">
                                                <table cellpadding="4px" class="table_Nav">
                                                    <tr>
                                                        <th><sup>即時</sup></th>
                                                        <th>OP_SEQ</th>
                                                        <th><asp:TextBox ID="TextBox_LH_FH_OPSEQ" runat="server" title="請輸入站點四碼數字。不填寫即為全部。" Text="615" CssClass="TextBox_Under" AutoPostBack="True" OnTextChanged="TextBox_LH_FH_OPSEQ_TextChanged" onClick="textbox_Onclick_Clear('TextBox_LH_FH_OPSEQ')" ></asp:TextBox></th>
                                                        <th>ABBR</th>
                                                        <th><asp:TextBox ID="TextBox_LH_FH_ABBR" runat="server" title="請輸入三碼ABBR。不填寫即為全部。" CssClass="TextBox_Under" AutoPostBack="True" OnTextChanged="TextBox_LH_FH_ABBR_TextChanged" ></asp:TextBox></th>
                                                        <th>Lot Type</th>
                                                        <th><asp:DropDownList ID="DropDownList_LH_FH_LT" runat="server" CssClass="dropdownlist" style="width:99%;" AutoPostBack="True" OnSelectedIndexChanged="DropDownList_LH_FH_LT_SelectedIndexChanged"><asp:ListItem>ALL</asp:ListItem><asp:ListItem Selected>PROD&ENG</asp:ListItem><asp:ListItem>PROD</asp:ListItem><asp:ListItem>ENG</asp:ListItem><asp:ListItem>MQC</asp:ListItem></asp:DropDownList></th>
                                                        <th>Lot Status</th>
                                                        <th><asp:DropDownList ID="DropDownList_LH_FH_LS" runat="server" CssClass="dropdownlist" style="width:99%;" AutoPostBack="True" OnSelectedIndexChanged="DropDownList_LH_FH_LS_SelectedIndexChanged"><asp:ListItem>ALL</asp:ListItem><asp:ListItem>WAIT</asp:ListItem><asp:ListItem>HLDL</asp:ListItem><asp:ListItem>INPR</asp:ListItem><asp:ListItem>COMP</asp:ListItem></asp:DropDownList></th>
                                                        <th></th>
                                                        <th rowspan="2">Key Word</th>
                                                        <th rowspan="2"><asp:TextBox ID="TextBox_LH_FH_KeyWord" runat="server" CssClass="TextBox_Under" Width="99%" AutoPostBack="True" OnTextChanged="TextBox_LH_FH_KeyWord_TextChanged"></asp:TextBox></th>
                                                        <th rowspan="2"><asp:Button ID="Button_LH_FH_Query" runat="server" Text="Query" OnClick="Button_LH_FH_Query_Click" CssClass="button" style="width:50px;height:50px;"/></th>
                                                        <th rowspan="2"> 
                                                            <asp:UpdateProgress ID="UpdateProgress_LH_FH_Query" runat="server" AssociatedUpdatePanelID="UpdatePanel_LH_FH_Pool" DisplayAfter="0">
                                                                <ProgressTemplate><asp:Image ID="Image_LH_FH_Searching" ImageUrl="img/LOADING.gif" Width="20px" runat="server" /></ProgressTemplate>
                                                            </asp:UpdateProgress>
                                                        </th>
                                                        <th rowspan="2">
                                                            <!-- 自動搜尋開關 -->
                                                            <asp:UpdatePanel ID="UpdatePanel_LH_FH_Auto_Query" runat="server" UpdateMode="Conditional"> 
                                                                <ContentTemplate>
                                                                    <div class="py-3 d-flex justify-content-center">
                                                                        <div>
                                                                                自動搜尋 : OFF
                                                                            <label class="switch">
                                                                                <input runat="server" type="checkbox" onclick='LH_FH_CLP_Auto_Query_Switch("HiddenField_LH_FH_Auto_Query_Flag")'>
                                                                                <span class="slider"></span>
                                                                            </label>
                                                                                ON
                                                                        </div>
                                                                    </div>
                                                                    <asp:HiddenField ID="HiddenField_LH_FH_Auto_Query_Flag" runat="server" Value="OFF" />
                                                                </ContentTemplate>
                                                            </asp:UpdatePanel>
                                                        </th>
                                                        <th rowspan="2">
                                                            <img alt="匯出 Excel" src="img/EXCEL.png" onmouseout="javascript:this.style.cursor='default';" onmouseover="javascript:this.style.cursor='pointer';" onclick="ExportExcel('HiddenField_LH_FH_CLP_RawData_For_Export_Excel','LH_FH_CLP')" style="width:22px;" />
                                                        </th>
                                                    </tr>
                                                    <tr>
                                                        <th><sup>歷史</sup></th>
                                                        <th>H_OP_SEQ</th>
                                                        <th><asp:TextBox ID="TextBox_LH_FH_H_OPSEQ" runat="server" title="請輸入站點四碼數字。不填寫即為全部。" CssClass="TextBox_Under" ></asp:TextBox></th>
                                                        <th>H_EQP</th>
                                                        <th><asp:TextBox ID="TextBox_LH_FH_H_EQP" runat="server" title="" CssClass="TextBox_Under" ></asp:TextBox></th>
                                                        <th>開始日期</th>
                                                        <th>
                                                            <asp:TextBox ID="TextBox_LH_FH_Start" runat="server" placeholder="開始日期" autocomplete="off" CssClass="TextBox_Under" style=" text-align:center;" ></asp:TextBox>
                                                            <asp:DropDownList ID="DropDownList_LH_FH_Start_Time" runat="server" CssClass="dropdownlist" style="min-width:60px;width: 60px;"></asp:DropDownList>
                                                        </th>
                                                        <th>結束日期</th>
                                                        <th>
                                                            <asp:TextBox ID="TextBox_LH_FH_End" runat="server" placeholder="結束日期" autocomplete="off" CssClass="TextBox_Under" style=" text-align:center;" AutoPostBack="True" OnTextChanged="TextBox_LH_FH_End_TextChanged" ></asp:TextBox>
                                                            <asp:DropDownList ID="DropDownList_LH_FH_End_Time" runat="server" CssClass="dropdownlist" style="min-width:60px;width: 60px;"></asp:DropDownList>
                                                        </th>
                                                        <th><img alt="清空歷史條件" src="img/clear-filter.png" title="清空歷史條件" style="width:24px;" onmouseout="javascript:this.style.cursor='default';" onmouseover="javascript:this.style.cursor='pointer';" onclick="LH_FH_Clear_Hisory_Filter()" /></th>
                                                    </tr>
                                                </table>
                                            </div>
                                            <div style="position: absolute;top: 13%;color:blue;font-size: medium;">※ 共 <asp:Label ID="Label_LH_FH_Query_Result" runat="server" Text=""></asp:Label> 筆 / <asp:Label ID="Label_LH_FH_Query_Result_Lot_Count" runat="server" Text=""></asp:Label> 批 / <asp:Label ID="Label_LH_FH_Query_Result_Sheet_Count" runat="server" Text=""></asp:Label> 片</div>

                                            <!-- 內容主表 -->
                                            <div id="div_LH_FH_Pool" style="border: 0.1px solid gray;min-height:500px;">
                                                <%=div_LH_FH_Pool_InnerHTML %>
                                            </div>

                                            <asp:HiddenField ID="HiddenField_LH_FH_CLP_RawData_For_Export_Excel" runat="server" Value="" />

                                        </ContentTemplate>
                                        <Triggers>
                                            <asp:AsyncPostBackTrigger ControlID="Button_LH_FH_Query" />
                                        </Triggers>
                                    </asp:UpdatePanel>
                                </div>
                            </div>    
                            
                            <!-- 候選列表 -->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Candidate Pool</div>
                                <div class="div_Card_2_Body">
                                    <div style="text-align: right;">
                                        <table cellpadding="4px" class="table_Nav" style="margin:unset;">
                                            <tr>
                                                <th><input type="text" id="textbox_LH_FH_ALL_BY_LOT" class="TextBox_Under" /><input type="button" value="Add+" onclick="LH_FH_ALL_BY_LOT_Add_To_Candidate_Click()" class="button" /></th>
                                                <th>Lot Hold & Future Hold 已選清單 / 共 : <asp:Label ID="lb_LH_FH_Candidate_Count" runat="server" Text="0"></asp:Label> 筆</th>
                                            </tr>
                                        </table>
                                    </div>
                                    <div id="div_LH_FH_Candidate" style="border: 0.1px solid gray;min-height:300px;" runat="server"></div>
                                </div>
                            </div>

                            <!--WEB Service-->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Web Service 操作</div>
                                <div class="div_Card_2_Body" style="display: flex;">
                                    <div>
                                        <table cellpadding="4px" style="text-align:left;">
                                            <!-- WS Lot Hold -->
                                            <tr><th>Lot Hold </th><th><asp:TextBox ID="TextBox_LH_Hold_Not" Placeholder="Lot Hold Comment" runat="server" CssClass="TextBox_Under" Width="300px"></asp:TextBox></th><th><asp:DropDownList ID="DropDownList_LH_DEPT" runat="server" CssClass="dropdownlist"></asp:DropDownList></th><th><input id="btn_Lot_Hold_Submit" runat="server" type="submit" class="button" value="Lot Hold Submit" onclick="WS_Submit_Send_Check('LOT_HOLD')" /></th><th><asp:Label ID="Label_LH_WS_Result" runat="server" Text=""></asp:Label></th><th><asp:Label ID="Label_LH_FH_WS_Result" runat="server" Text=""></asp:Label></th></tr>
                                            <!-- WS Future Hold -->
                                            <tr><th>Future Hold </th><th><asp:TextBox ID="TextBox_FH_Hold_Not" Placeholder="Future Hold Comment" runat="server" CssClass="TextBox_Under" Width="300px"></asp:TextBox></th><th><asp:DropDownList ID="DropDownList_FH_DEPT" runat="server" CssClass="dropdownlist"></asp:DropDownList></th>
                                                <th><asp:TextBox ID="TextBox_FH_Hold_OP_SEQ" placeholder="OP_SEQ" runat="server" CssClass="TextBox_Under" Width="105px" onkeypress="return isNumberKey(event)"></asp:TextBox></th>
                                                <th><input id="btn_Future_Hold_Submit" runat="server" type="submit" class="button" value="Future Hold Submit" onclick="WS_Submit_Send_Check('FUTURE_HOLD')" /></th>
                                            </tr>
                                            <!-- WS Change_Lot_Priority -->
                                            <tr>
                                                <th>Change Priority</th><th><asp:TextBox ID="TextBox_CLP_Not" Placeholder="Change Lot Priority Comment" runat="server" CssClass="TextBox_Under" Width="300px"></asp:TextBox><th><asp:DropDownList ID="DropDownList_CLP_TYPE" runat="server" CssClass="dropdownlist"><asp:ListItem>SRSH</asp:ListItem><asp:ListItem>RUSH</asp:ListItem><asp:ListItem>NOML</asp:ListItem></asp:DropDownList></th></th><th><input id="btn_Change_Lot_Priority_Submit" runat="server" type="submit" class="button" value="Change Submit" onclick="WS_Submit_Send_Check('CHANGE_LOT_PRIORITY')" /></th>
                                            </tr>
                                        </table>
                                    </div>
                                    <!-- 查詢 OP SEQ 對應出 OP ID 給 USER 看 -->
                                    <div>
                                        <asp:UpdatePanel ID="UpdatePanel_FH_ROUTE_PREVIEW" runat="server" UpdateMode="Conditional" ChildrenAsTriggers="false">
                                            <ContentTemplate>
                                                <fieldset>
                                                    <legend style="text-align: left;">Future Hold Route Preview <img src="img/hepl.png" width="14" title="※ 請先選擇 LOT 進 Candidate Pool 後，填入 OP_SEQ 按下查詢按鈕。" onmouseout="javascript:this.style.cursor='default';" onmouseover="javascript:this.style.cursor='help';"></legend>
                                                    <div style="text-align:left;margin: 1%;font-size:14px;"><span>查詢 : </span><asp:ImageButton ID="ImageButton_FH_Route_Preview_Refresh" ImageUrl="img/search.png" Width="15" runat="server" OnClick="TextBox_FH_Hold_OP_SEQ_TextChanged" /></div>
                                                    <div style="overflow: auto;height: 9vh;width: 20vw;">
                                                        <asp:GridView ID="GV_Future_Hold_Route_Preview" runat="server" CssClass="table_Show_Small"></asp:GridView>
                                                    </div>
                                                </fieldset>
                                            </ContentTemplate>
                                            <Triggers>
                                                <asp:AsyncPostBackTrigger ControlID="ImageButton_FH_Route_Preview_Refresh" />
                                            </Triggers>
                                        </asp:UpdatePanel>
                                    </div>
                                        
                                </div>
                            </div>

                            <asp:HiddenField ID="HiddenField_LH_Candiate_InnerHTML" runat="server" OnValueChanged="HiddenField_LH_Candiate_InnerHTML_ValueChanged" Value="" />
                            <asp:HiddenField ID="HiddenField_LH_Comment" runat="server" Value="" />

                            <asp:HiddenField ID="HiddenField_FH_Candiate_Abbr" runat="server" Value="" />
                            <asp:HiddenField ID="HiddenField_FH_Candiate_InnerHTML" runat="server" OnValueChanged="HiddenField_FH_Candiate_InnerHTML_ValueChanged" Value="" />
                            <asp:HiddenField ID="HiddenField_FH_Comment" runat="server" Value="" />
                            <asp:HiddenField ID="HiddenField_FH_OP_SEQ" runat="server" Value="" />
                        
                            <asp:HiddenField ID="HiddenField_CLP_Candiate_InnerHTML" runat="server" OnValueChanged="HiddenField_CLP_Candiate_InnerHTML_ValueChanged" Value="" />
                            <asp:HiddenField ID="HiddenField_CLP_Comment" runat="server" Value="" />

                        </div>

                        <!-- ★★ Quit Sampling ★★ -->
                        <div id="tab_Quit_Sampling" class="tab-inner" style=" margin:auto; display:none;">
   
                            <!-- 篩選列表 -->                      
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">
                                    Select Pool
                                    <div style="position: absolute;top: 2.3%;left: 1%;font-weight:normal;font-size:small;color:blue;">※ 更新時間 : <asp:Label ID="Label_QS_Updatetime" runat="server" Text=""></asp:Label></div>
                                </div>
                                <div class="div_Card_2_Body">
                                    <div id="div_Quit_Sampling_Nav" style="display: flex; width:100%;">
                                        <div id="div_QS_Main_HighChart" runat="server" style=" width:65%;height:340px;"></div><%=div_QS_Main_HighChart_InnerHTML %>                                        
                                        
                                        <div style=" width:35%;max-height: 35vh;"><%=div_QS_Main_Summary_Table_InnerHTML %></div>

                                        <asp:Button ID="Button_QS_Query" runat="server" Text="Query" OnClick="Button_QS_Query_Click" style="display:none;"/>
                                    </div>

                                    <div style="position: absolute;top: 8%;left: 1.5%;z-index: 998;" title="<div style='color:blue;'>※ Tips : 滑鼠游標在圖上的任意位置後，點擊左鍵並往下拖動，可實現拖拉放大效果。拖動後，右上角會自動出現 復原按鈕 【Reset zoom】。示範如下圖 : <br /><img src='img/QuitSampling_Chart_Zoon_In_Out.gif' /></div>" onmouseout="javascript:this.style.cursor='default';" onmouseover="javascript:this.style.cursor='help';">支持縮放功能</div>
                                    
                                    <!-- 全部顯示按鈕 -->
                                    <div style="position: absolute;top: 45%;left: 2.5%;z-index: 998;" onmouseout="javascript:this.style.cursor='default';" onmouseover="javascript:this.style.cursor='pointer';" ><img alt="Show_All" src="img/all.png" width="28" title="顯示全部" onclick="JS_QS_HighChart_Main_Table_Selected_All()" /></div>
                                    <div style="position: absolute;bottom: 1.2%;right: 3.2%;z-index: 998;">※ Tips : 如果 TRANS_USER 是機台，懸停可顯示此機台最後一次 Sampling Trans 紀錄。 ※ Tips : (LS = HLDL) + (MAX_QT_END_TIME - 現在時間) → <span style="color:orange;">介於 5~10小時 : 橘色</span> / <span style="color:red;">小於 5小時 : 紅色</span></div>
               
                                    <div id="div_Quit_Sampling_Pool" style="border: 0.1px solid gray;margin: auto auto 1%;">
                                        <%=div_QS_Pool_InnerHTML %>
                                    </div>
                                </div>
                            </div>

                            <!-- 候選列表 -->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Candidate Pool</div>
                                <div class="div_Card_2_Body">
                                    <div style="text-align: left;margin:0.2%;">Quit Sampling 已選清單 / 共 : <asp:Label ID="lb_QS_Candidate_Count" runat="server" Text="0"></asp:Label> 筆</div>
                                    <div id="div_QS_Candidate" style="border: 0.1px solid gray;min-height:300px;" runat="server"></div>
                                </div>
                            </div>
                                
                            <!--WEB Service-->                        
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Web Service 操作</div>
                                <div class="div_Card_2_Body">
                                    <table cellpadding="4px">
                                        <tr><th><label style="color:red; text-decoration:none;">*</label> Quit Sampling Note : </th><th><asp:TextBox ID="TextBox_QS_Not" runat="server" CssClass="TextBox_Under" Width="300px"></asp:TextBox></th><th><input id="btn_Quit_Sampling" runat="server" type="submit" class="button" value="Submit" onclick="WS_Submit_Send_Check('Quit_Sampling')" /></th></tr>
                                    </table>
                                </div>
                            </div>
                  
                            <asp:HiddenField ID="HiddenField_QS_Candiate_InnerHTML" runat="server" OnValueChanged="HiddenField_QS_Candiate_InnerHTML_ValueChanged" Value="" />
                            <asp:HiddenField ID="HiddenField_QS_Comment" runat="server" Value="" />

                        </div>

                        <!-- ★★ Eqp Capability Change ★★ -->
                        <div id="tab_Eqp_Capability_Change" class="tab-inner" style=" margin:auto; display:none;">
                       
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Select Pool</div>
                                <div class="div_Card_2_Body">
                                    <asp:UpdatePanel ID="UpdatePanel_Eqp_Capability_Change_Pool" runat="server"  UpdateMode="Conditional">
                                        <ContentTemplate>
                                            <!-- 搜尋導航欄 -->
                                            <div id="div_Eqp_Capability_Change_Nav" style="height:85px;">
                                                <asp:Panel ID="Panel_Eqp_Capability_Change_Nav" runat="server" DefaultButton="Button_ECC_Query">
                                                    <table cellpadding="4px" class="table_Nav">
                                                        <tr>
                                                            <th>ROUTE ID</th>
                                                            <th style="width:120px;"><asp:TextBox ID="TextBox_ECC_ROUTEID" runat="server" title="支援模糊查詢。不填寫即為全部。" placeholder="ex : MD1_12" CssClass="TextBox_Under" style="width:99%;" onClick="textbox_Onclick_Clear('TextBox_ECC_ROUTEID')" ></asp:TextBox></th>                  
                                                            <th>OP SEQ</th>
                                                            <th><asp:TextBox ID="TextBox_ECC_OPSEQ" runat="server" title="請輸入站點四碼數字。不填寫即為全部。" placeholder="ex : 839" CssClass="TextBox_Under" onClick="textbox_Onclick_Clear('TextBox_ECC_OPSEQ')" ></asp:TextBox></th>
                                                            <th>OP ID</th>
                                                            <th><asp:TextBox ID="TextBox_ECC_OPID" runat="server" title="支援模糊查詢。不填寫即為全部。" placeholder="ex : AS%IEX" CssClass="TextBox_Under" onClick="textbox_Onclick_Clear('TextBox_ECC_OPID')" ></asp:TextBox></th>
                                                            <th>RECIPE_ID</th>
                                                            <th style="width:120px;"><asp:TextBox ID="TextBox_ECC_RECID" runat="server" title="支援模糊查詢。不填寫即為全部。" placeholder="ex : 43200432%" CssClass="TextBox_Under" style="width:99%;" onClick="textbox_Onclick_Clear('TextBox_ECC_RECID')" ></asp:TextBox></th>
                                                            <th>LOT ID</th>
                                                            <th style="width:120px;"><asp:TextBox ID="TextBox_ECC_LOT_ID" runat="server" title="利用 LOT_ID 查詢 EQP GROUP。" CssClass="TextBox_Under" style="width:99%;" AutoPostBack="True" OnTextChanged="TextBox_ECC_LOT_ID_TextChanged" onClick="textbox_Onclick_Clear('TextBox_ECC_EQPGROUP');textbox_Onclick_Clear('TextBox_ECC_LOT_ID')"></asp:TextBox></th>
                                                            <th>EQP Group</th>
                                                            <th><asp:TextBox ID="TextBox_ECC_EQPGROUP" runat="server" title="支援模糊查詢。不填寫即為全部。" placeholder="ex : $CAR-GTA-MD1_12" CssClass="TextBox_Under" style="width:99%;" onClick="textbox_Onclick_Clear('TextBox_ECC_EQPGROUP');textbox_Onclick_Clear('TextBox_ECC_LOT_ID')"></asp:TextBox></th>
                                                            <th><img src="img\tips.png" width="22" title="模糊查詢說明，字串間可以 % 代表模糊，ex : $CAR%MD1_12" /></th>
                                                            <th>EQP ID</th>
                                                            <th><asp:TextBox ID="TextBox_ECC_EQPID" runat="server" title="支援模糊查詢。不填寫即為全部。" CssClass="TextBox_Under"></asp:TextBox></th>
                                                            <th><asp:Button ID="Button_ECC_Query" runat="server" Text="Query" CssClass="button" style="width:50px;height:50px;" OnClick="Button_ECC_Query_Click" /></th>
                                                            <th> 
                                                                <asp:UpdateProgress ID="UpdateProgress_ECC_Query" runat="server" AssociatedUpdatePanelID="UpdatePanel_Eqp_Capability_Change_Pool" DisplayAfter="0">
                                                                    <ProgressTemplate><asp:Image ID="Image_ECC_Searching" ImageUrl="img/LOADING.gif" Width="20px" runat="server" /></ProgressTemplate>
                                                                </asp:UpdateProgress>
                                                            </th>
                                                            <th>共 <asp:Label ID="Label_ECC_Query_Result" runat="server" Text=""></asp:Label> 筆</th>
                                                            <th><asp:Label ID="Label_ECC_Query_Result_Tips" runat="server" Text="" ForeColor="Red"></asp:Label></th>
                                                        </tr>
                                                    </table>
                                                </asp:Panel>
                                                <div style="position: absolute;top: 14.5%;right: 3.2%;z-index: 998;"><label style="color:blue; text-decoration:none;">※Tips : 盲搜請加 %</label></div>
                                            </div>

                                            <!-- 內容主表 -->
                                            <div id="div_Eqp_Capability_Change_Pool" style="border: 0.1px solid gray;min-height:300px;">
                                                <%=div_ECC_Pool_InnerHTML %>
                                            </div>

                                        </ContentTemplate>
                                        <Triggers>
                                            <asp:AsyncPostBackTrigger ControlID="Button_ECC_Query" />
                                        </Triggers>
                                    </asp:UpdatePanel>
                                </div>
                            </div>

                            <!-- 整合停機 List -->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">整合停機清單</div>
                                <div class="div_Card_2_Body">
                                    <div style="position: absolute;top: 15%;right: 2.5%;z-index: 998;color: blue;">※ Tips : 24小時內生成 : 紅色</div>
                                    <div id="div_Eqp_Capability_INT_Close">
                                        <asp:UpdatePanel ID="UpdatePanel_Eqp_Capability_INT_Close" runat="server"  UpdateMode="Conditional">
                                            <ContentTemplate>
                                                <!-- 搜尋導航欄 -->
                                                <div>
                                                    <table cellpadding="4px" class="table_Nav">
                                                        <tr>
                                                            <th>MFG Priority</th><td><asp:DropDownList ID="DropDownList_ECC_INT_HIS_MFG_PRI" runat="server" CssClass="dropdownlist" style="width:99%;"><asp:ListItem>ALL</asp:ListItem><asp:ListItem>SRSH</asp:ListItem><asp:ListItem>HOT</asp:ListItem><asp:ListItem>NORM</asp:ListItem></asp:DropDownList></td>
                                                            <th>Product</th><td><asp:DropDownList ID="DropDownList_ECC_INT_HIS_PROD" runat="server" CssClass="dropdownlist" style="width:99%;"></asp:DropDownList></td>
                                                            <th>EQP</th><td><asp:TextBox ID="TextBox_ECC_INT_HIS_EQP" runat="server" title="支援模糊查詢，請加入 %" placeholder="ex : CAR-%" CssClass="TextBox_Under" ></asp:TextBox></td>
                                                            <th>OP SEQ</th><td><asp:TextBox ID="TextBox_ECC_INT_HIS_OPSEQ" runat="server" title="請輸入站點四碼數字。不填寫即為全部。" placeholder="ex : 839" CssClass="TextBox_Under" ></asp:TextBox></td>
                                                            <th>Department</th><td><asp:DropDownList ID="DropDownList_ECC_INT_HIS_DEPT" runat="server" CssClass="dropdownlist" style="width:99%;"></asp:DropDownList></td>
                                                            <%--
                                                            <th>Priority</th><td><asp:DropDownList ID="DropDownList_ECC_INT_HIS_PRIO" runat="server" CssClass="dropdownlist" style="width:99%;"><asp:ListItem>ALL</asp:ListItem><asp:ListItem>Low</asp:ListItem><asp:ListItem>Middle</asp:ListItem><asp:ListItem>High</asp:ListItem><asp:ListItem>異常事件</asp:ListItem><asp:ListItem>廠外交接</asp:ListItem><asp:ListItem>廠內交接</asp:ListItem></asp:DropDownList></td>
                                                            <th>Run Check</th><td><asp:DropDownList ID="DropDownList_ECC_INT_HIS_RC" runat="server" CssClass="dropdownlist" style="width:99%;"><asp:ListItem>ALL</asp:ListItem><asp:ListItem>OK</asp:ListItem><asp:ListItem>NG</asp:ListItem></asp:DropDownList></td>
                                                            --%>
                                                            <th>Status</th><td><asp:DropDownList ID="DropDownList_ECC_INT_HIS_STATUS" runat="server" CssClass="dropdownlist" style="width:99%;"><asp:ListItem>Y</asp:ListItem><asp:ListItem Selected>N</asp:ListItem></asp:DropDownList></td>
                                                            <th><asp:Button ID="Button_ECC_INT_HIS_Query" runat="server" Text="Query" CssClass="button" style="width:50px;height:50px;" OnClick="Button_ECC_INT_HIS_Query_Click" /></th>
                                                            <th>共 <asp:Label ID="Label_ECC_INT_STOP_Query_Result" runat="server" Text=""></asp:Label> 筆</th>
                                                        </tr>
                                                    </table>
                                                </div>
                                
                                                <!-- 內容主表 -->
                                                <div id="div_Eqp_Capability_INT_Close_Main_Table" style="border: 0.1px solid gray;min-height:300px;"><%=div_ECC_INT_Stop_List_InnerHTML %></div>
                                                
                                                <asp:HiddenField ID="HiddenField_MFG_PRI_Change_In_Stop_List" runat="server" Value="" OnValueChanged="HiddenField_MFG_PRI_Change_In_Stop_List_ValueChanged" />

                                            </ContentTemplate>
                                            <Triggers>
                                                <asp:AsyncPostBackTrigger ControlID="Button_ECC_INT_HIS_Query" />             
                                                <asp:AsyncPostBackTrigger ControlID="HiddenField_MFG_PRI_Change_In_Stop_List" />
                                            </Triggers>
                                        </asp:UpdatePanel>
                                        
                                    </div>
                                </div>
                            </div>

                        </div>

                        <!-- ★★ Batch In/Out ★★ -->
                        <div id="tab_Batch_In_Out" class="tab-inner" style=" margin:auto; display:none;">
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Select Pool (<input type="button" value="9000" class="button" onclick="Batch_In_Out_Quick_Filter('9000')" /> / <input type="button" value="9500" class="button" onclick="Batch_In_Out_Quick_Filter('9500')" />)</div>
                                <div class="div_Card_2_Body">
                                    <asp:UpdatePanel ID="UpdatePanel_Batch_In_Out_Pool" runat="server"  UpdateMode="Conditional">
                                        <ContentTemplate>
                                            <asp:Button ID="Button_BIO_Refresh" runat="server" Text="Refresh" CssClass="button" style="height:25px;" OnClick="Button_BIO_Refresh_Click" />
                                            <%=div_BIO_Pool_InnerHTML %>
                                        </ContentTemplate>
                                        <Triggers>
                                            <asp:AsyncPostBackTrigger ControlID="Button_BIO_Refresh" />
                                        </Triggers>
                                    </asp:UpdatePanel>
                                </div>
                            </div>
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Candidate Pool</div>
                                <div class="div_Card_2_Body">
                                    <div style="text-align: left;margin:0.2%;">Batch In/Out 已選清單 / 共 : <asp:Label ID="lb_BIO_Candidate_Count" runat="server" Text="0"></asp:Label> 筆</div>
                                    <div id="div_Batch_In_Out_Candidate" style="border: 0.1px solid gray;min-height:300px;" runat="server"></div>
                                </div>
                            </div>
                      
                            <!--WEB Service-->                        
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Web Service 操作</div>
                                <div class="div_Card_2_Body">
                                    <table cellpadding="4px">
                                        <tr><th><label style="color:red; text-decoration:none;">*</label> Batch In/Out Note : </th><th><asp:TextBox ID="TextBox_BIO_Not" runat="server" CssClass="TextBox_Under" Width="300px"></asp:TextBox></th><th><input  id="btn_Batch_InOut" runat="server" type="submit" class="button" value="Submit" onclick="WS_Submit_Send_Check('Batch_In_Out')" /></th></tr>
                                    </table>
                                </div>
                            </div>

                            <!--(滑動視窗) 即時履歷 -->    
                            <div id="draggable" style="border:1px solid black; border-radius:4px; box-shadow: 0 0.15rem 1.75rem 0 rgba(58,59,69,.15); background-color:white; position: fixed; right:2.6%;top:12.5%;padding: 0.5%; z-index:999;width:35%; max-height:235px;">
                                <asp:UpdatePanel ID="UpdatePanel_Batch_In_Out_Real_Time_His" runat="server"  UpdateMode="Conditional">
                                    <ContentTemplate>
                                        <div style="font-size:medium;">【 即 時 履 歷 】自動更新(5min) : <asp:Label ID="lb_BIO_Real_Time_Time" runat="server"></asp:Label> / 自動更新 : <span id="sp_BIO_Real_Time_His_On_Or_Off" onmouseout="javascript:this.style.cursor='default';" onmouseover="javascript:this.style.cursor='pointer';" onclick="BIO_Real_Time_Auto_Refresh_On_Or_Off('OFF')">ON</span> / <asp:ImageButton ID="Img_Button_Batch_In_Out_Real_Time_His_Query" runat="server" style="height:16px;" ImageUrl="img\all.png" OnClick="Img_Button_Batch_In_Out_Real_Time_His_Query_Click" /> / 視窗可拖拉移動 / <span><label id="lb_BIO_Real_Time_His_Fold_UnFold" onmouseout="javascript:this.style.cursor='default';" onmouseover="javascript:this.style.cursor='pointer';" onclick="Fold_Unfold('div_BIO_Real_Time_His_Table_Content','lb_BIO_Real_Time_His_Fold_UnFold')" style="font-weight:bold;">收合-</label></span></div>    
                                        <%=div_BIO_Real_Time_His_InnerHTML %>
                                        <!-- 自動更新 -->
                                        <asp:Timer ID="Timer_Auto_Refresh_BIO_Real_Time_His" runat="server" ontick="Timer_Auto_Refresh_BIO_Real_Time_His_Tick" Interval="300000"></asp:Timer>
                                    </ContentTemplate>
                                    <Triggers>
                                        <asp:AsyncPostBackTrigger ControlID="Img_Button_Batch_In_Out_Real_Time_His_Query" />
                                        <asp:AsyncPostBackTrigger ControlID="Timer_Auto_Refresh_BIO_Real_Time_His" />
                                    </Triggers>
                                </asp:UpdatePanel>
                            </div>

                            <asp:HiddenField ID="HiddenField_BIO_Candiate_InnerHTML" runat="server" OnValueChanged="HiddenField_BIO_Candiate_InnerHTML_ValueChanged"  Value="" />
                            <asp:HiddenField ID="HiddenField_BIO_Comment" runat="server" Value="" />

                        </div>

                        <!-- ★★ Model Change ★★ -->
                        <div id="tab_Model_Change" class="tab-inner" style=" margin:auto; display:none;">

                            <div style="display:flex;">

                                <!-- 左側區塊 -->
                                <div style="width:47vw;margin: 0.5%;">
                                    <!-- 篩選列表 -->
                                    <div class="div_Card_2" style="width:100%;height:81vh;margin: 0.5%;">
                                        <div class="div_Card_2_Title">Select Pool</div>
                                        <div class="div_Card_2_Body">
                                            <asp:UpdatePanel ID="UpdatePanel_Model_Change_Pool" runat="server" UpdateMode="Conditional">
                                                <ContentTemplate>
                                                    <!-- 搜尋導航欄 -->
                                                    <div id="div_Model_Change_Nav">
                                                        <table cellpadding="4px" class="table_Nav">
                                                            <tr>
                                                                <th>OP_SEQ</th><th><asp:DropDownList ID="DropDownList_MC_OPSEQ" runat="server" CssClass="dropdownlist" style="width:99%;" AutoPostBack="True"><asp:ListItem>10</asp:ListItem><asp:ListItem Selected>30</asp:ListItem><asp:ListItem>90</asp:ListItem><asp:ListItem>200</asp:ListItem><asp:ListItem>210</asp:ListItem><asp:ListItem>600</asp:ListItem><asp:ListItem>610</asp:ListItem><asp:ListItem>804</asp:ListItem><asp:ListItem>819</asp:ListItem><asp:ListItem>1070</asp:ListItem><asp:ListItem>1200</asp:ListItem><asp:ListItem>5000</asp:ListItem><asp:ListItem>9000</asp:ListItem><asp:ListItem>9500</asp:ListItem></asp:DropDownList></th>
                                                                <th>ABBR</th><th><asp:TextBox ID="TextBox_MC_ABBR" runat="server" title="請輸入三碼ABBR。不填寫即為全部。" CssClass="TextBox_Under" AutoPostBack="True" onClick="textbox_Onclick_Clear('TextBox_MC_ABBR')"></asp:TextBox></th>
                                                                <th>LS</th><th><asp:DropDownList ID="DropDownList_MC_LS" runat="server" CssClass="dropdownlist" style="width:99%;" AutoPostBack="True"><asp:ListItem>ALL</asp:ListItem><asp:ListItem>WAIT</asp:ListItem><asp:ListItem>HLDL</asp:ListItem><asp:ListItem>INPR</asp:ListItem><asp:ListItem>COMP</asp:ListItem></asp:DropDownList></th>
                                                                <th>LT</th><th><asp:DropDownList ID="DropDownList_MC_LT" runat="server" CssClass="dropdownlist" style="width:99%;" AutoPostBack="True"><asp:ListItem>ALL</asp:ListItem><asp:ListItem Selected>PROD&ENG</asp:ListItem><asp:ListItem>PROD</asp:ListItem><asp:ListItem>ENG</asp:ListItem><asp:ListItem>MQC</asp:ListItem></asp:DropDownList></th>
                                                                <th>Key Word</th><th><asp:TextBox ID="TextBox_MC_KeyWord" runat="server" CssClass="TextBox_Under" Width="99%" AutoPostBack="True"></asp:TextBox></th>
                                                                <th><asp:Button ID="Button_MC_Query" runat="server" Text="Query" CssClass="button" style="width:50px;height:30px;" OnClick="Button_MC_Query_Click"/></th>
                                                            </tr>
                                                        </table>
                                                    </div>
                                                    <div style="margin: 0.5vh auto 0.5vh;text-align:start;">共 <asp:Label ID="lb_MC_Pool_Count" runat="server" Text="0"></asp:Label> 筆</div>
                                                    <!-- 內容主表 -->
                                                    <div id="div_Model_Change_Pool" style="border: 0.1px solid gray;min-height: 550px;">
                                                        <%=div_MC_Pool_InnerHTML %>
                                                    </div>
                                                </ContentTemplate>
                                                <Triggers>
                                                    <asp:AsyncPostBackTrigger ControlID="Button_MC_Query" />
                                                </Triggers>
                                            </asp:UpdatePanel>
                                        </div>
                                    </div>
                                </div>

                                <!-- 右側區塊 -->
                                <div style="width:47vw;margin: 0.5%;">
                                    <!-- 候選列表 -->
                                    <div class="div_Card_2" style="width:100%;height: 50vh;margin: 0.5% 0.5% 0.5vh 0.5%;">
                                        <div class="div_Card_2_Title">Candidate Pool</div>
                                        <div class="div_Card_2_Body">
                                            <div>
                                                <table cellpadding="4px" class="table_Nav" style="margin: inherit;">
                                                    <tr>
                                                        <th>Model Change 已選清單 / 共 : <asp:Label ID="lb_MC_Candidate_Count" runat="server" Text="0"></asp:Label> 筆</th>
                                                    </tr>
                                                </table>
                                                <div id="div_Model_Change_Candidate" style="border: 0.1px solid gray;min-height:355px;" runat="server"></div>
                                            </div>
                                        </div>
                                    </div>
                                    <!--WEB Service-->
                                    <div class="div_Card_2" style="width:100%;height: 30vh;margin: 0.5vh 0.5% 0.5% 0.5%;">
                                        <div class="div_Card_2_Title">Web Service 操作</div>
                                        <div class="div_Card_2_Body">
                                            <asp:UpdatePanel ID="UpdatePanel_Model_Change_WebService" runat="server" UpdateMode="Conditional">
                                                <ContentTemplate>

                                                    <table cellpadding="4px" style="text-align:start;font-size:medium;">
                                                        <tr><th><label style="color:red; text-decoration:none;">*</label> Available Abbr List</th><td><asp:DropDownList ID="DropDownList_MC_Candidate_Abbr" runat="server" CssClass="dropdownlist" style="width:12vw;" AutoPostBack="True"></asp:DropDownList></td><td><input id="btn_Model_Change" runat="server" type="submit" class="button" value="Submit" onclick="WS_Submit_Send_Check('Model_Change')" /></td></tr>
                                                        <tr style="display: none;"><th><label style="color:red; text-decoration:none;">*</label> Change Model Note</th><td><asp:TextBox ID="TextBox_MC_Not" runat="server" CssClass="TextBox_Under" Width="300px" Text="WebService"></asp:TextBox></td></tr>
                                                    </table>
                                                    <hr />
                                                    <ul style="text-align:start;list-style-type:auto;font-size:medium;">
                                                        <li style="margin: 0.5vh -1vw;">Available Abbr List 會依據 Candidate Pool 內容自動新增。</li>
                                                        <li style="margin: 0.5vh -1vw;">每次僅可 Change 單一種 Model & Abbr。</li>
                                                        <li style="margin: 0.5vh -1vw;">其餘 Candidate Pool 中不同 Model 的 Lot 將失敗。</li>
                                                        <li style="margin: 0.5vh -1vw;">建議每次操作單一種 Model & Abbr。</li>
                                                    </ul>
   
                                                    <asp:HiddenField ID="HiddenField_MC_Selected_Abbr" runat="server" Value="" OnValueChanged="HiddenField_MC_Selected_Abbr_ValueChanged" />
                                                    <asp:HiddenField ID="HiddenField_MC_Selected_Model" runat="server" Value="" />

                                                </ContentTemplate>
                                                <Triggers>
                                                    <asp:AsyncPostBackTrigger ControlID="HiddenField_MC_Selected_Abbr" />
                                                </Triggers>
                                            </asp:UpdatePanel>
                                        </div>
                                    </div>
                                </div>

                                <asp:HiddenField ID="HiddenField_MC_User_Selected_Abbr" runat="server" Value="" />
                                <asp:HiddenField ID="HiddenField_MC_Comment" runat="server" Value="" />
                                <asp:HiddenField ID="HiddenField_MC_Candiate_InnerHTML" runat="server" Value="" OnValueChanged="HiddenField_MC_Candiate_InnerHTML_ValueChanged" />
                            </div>
                        </div>

                        <!-- ★★ Rework ★★ -->
                        <div id="tab_Rework" class="tab-inner" style=" margin:auto; display:none;">
                            <iframe id="iframe_RWK" src="Web_Service_Rework.aspx" style="width:100%;height:84vh;" frameborder="0" scrolling="yes" runat="server" ></iframe>
                        </div>

                        <!-- ★★ History ★★ -->
                        <div id="tab_History" class="tab-inner" style=" margin:auto; display:none;">

                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Web Service History</div>
                                <div class="div_Card_2_Body">
                                    <!-- 搜尋導航欄 -->
                                    <div id="div_History_Nav" style="height:85px;">
                                        <asp:Panel ID="Panel_History_Nav" runat="server" DefaultButton="btn_HIS_Query_For_Panel_">
                                            <table cellpadding="4px" class="table_Nav" style="max-width:50%;">
                                                <tr>
                                                    <th>類別</th>
                                                    <th><asp:DropDownList ID="DropDownList_HIS_TYPE" runat="server" CssClass="dropdownlist"><asp:ListItem>ALL</asp:ListItem><asp:ListItem>AURelease</asp:ListItem><asp:ListItem>AUHold</asp:ListItem><asp:ListItem>AUFuture</asp:ListItem><asp:ListItem>AUChangeLotPriority</asp:ListItem><asp:ListItem>AUQuitSampling</asp:ListItem><asp:ListItem>BUEqpCapabilityChange</asp:ListItem><asp:ListItem>AUFi</asp:ListItem><asp:ListItem>AUModelChange</asp:ListItem><asp:ListItem>BUDispatchListInfo</asp:ListItem><asp:ListItem>AUPredictSampling</asp:ListItem><asp:ListItem>AUUncomplete</asp:ListItem><asp:ListItem>AURework</asp:ListItem></asp:DropDownList></th>
                                                    <th>開始日期</th>
                                                    <th>
                                                        <asp:TextBox ID="TextBox_HIS_Start" runat="server" placeholder="開始日期" CssClass="TextBox_Under" style=" text-align:center;" ></asp:TextBox>
                                                    </th>
                                                    <th>結束日期</th>
                                                    <th>
                                                        <asp:TextBox ID="TextBox_HIS_End" runat="server" placeholder="結束日期" CssClass="TextBox_Under" style=" text-align:center;" ></asp:TextBox>
                                                    </th>
                                                    <th>工號</th>
                                                    <th><asp:TextBox ID="TextBox_HIS_EmpID" runat="server" CssClass="TextBox_Under"></asp:TextBox></th>
                                                    <th>
                                                        <asp:Button ID="btn_HIS_Query_For_Panel_" runat="server" Text="Query" OnClientClick="History_Query_Click('')" style="display:none;"/>
                                                        <input id="btn_HIS_Query" type="button" onclick="History_Query_Click('')" value="Query" class="button" runat="server" />
                                                    </th>
                                                    <th><div id="div_HIS_Loading_Img" style="display:none;"><asp:Image ID="Image_Loading" ImageUrl="img/LOADING.gif" Width="20px" runat="server" /></div></th>
                                                </tr>
                                            </table>
                                        </asp:Panel>
                                        <div style="max-width:90%;margin: auto 0% auto 8%;text-align: center;"><%=th_Dept_Button_List_InnerHTMl %></div>
                                    </div>
                                    <iframe id="iframe_HIS" src="Web_Service_History_Page.aspx" style="width:100%;height:64vh;" frameborder="0" scrolling="yes" runat="server" ></iframe>
                                </div>
                            </div>
                        </div>

                        <!-- ★★ Auto Job Monitor ★★ -->
                        <div id="tab_Auto_Job" class="tab-inner" style=" margin:auto; display:none;">
                            <div class="div_Card_2">                                
                                <div class="div_Card_2_Title">
                                    Auto Job Monitor Center <img alt="Refresh" src="img/Reset.png" style="width:16px;" onclick="document.getElementById('iframe_AJMC').contentWindow.location.reload();" onmousemove="this.style.cursor='pointer';" onmouseout="this.style.cursor='default';" />
                                    <div style="font-size: x-small;float: right;color:rgba(0, 80, 135);position: absolute;right: 1.5%;top: 2.5%;">※ 每15分鐘自動刷新</div>
                                </div>
                                <div class="div_Card_2_Body">
                                    <iframe id="iframe_AJMC" src="" style="width:100%;height:72vh;" frameborder="0" scrolling="yes" runat="server" ></iframe>
                                </div>
                            </div>
                        </div>

                        <!-- ★★ KPI ★★ -->
                        <div id="tab_KPI" class="tab-inner" style=" margin:auto; display:none;">
                            <div style="display:flex;margin:1%;">
                                <div class="div_Card_2" style="width:50%;margin-left: 0.5%; margin-right: 0.5%;">
                                    <div class="div_Card_2_Title">累積用量</div>
                                    <div class="div_Card_2_Body"><div id="div_KPI_Cumulative_Usage"></div><%=div_KPI_Cumulative_Usage_InnerHTML %></div>
                                </div>
                                <div class="div_Card_2" style="width:50%;margin-left: 0.5%; margin-right: 0.5%;">
                                    <div class="div_Card_2_Title">每日用量</div>
                                    <div class="div_Card_2_Body"><div id="div_KPI_Daily_Usage"></div><%=div_KPI_Daily_Usage_InnerHTML %></div>
                                </div>
                            </div>
                            <div style="display:flex;margin:1%;">
                                <div class="div_Card_2" style="width:50%;margin-left: 0.5%; margin-right: 0.5%;">
                                    <div class="div_Card_2_Title">Web Service 用量 (部門)</div>
                                    <div class="div_Card_2_Body"></div>
                                </div>
                                <div class="div_Card_2" style="width:50%;margin-left: 0.5%; margin-right: 0.5%;">
                                    <div class="div_Card_2_Title">OPI 用量 (部門)</div>
                                    <div class="div_Card_2_Body"></div>
                                </div>
                            </div>
                        </div>

                        <!-- ★★ TEST ★★ -->
                        <div id="tab_For_Test" class="tab-inner" style=" margin:auto; display:none;">
                            <div>Model Change</div>
                            <div><asp:Button ID="Button_MC_WS_Send" runat="server" Text="Change Submit" CssClass="button" style="height:25px;" OnClick="Button_MC_WS_Send_Click" /></div>
                            
                            <div>Dispatch Que</div>
                            <div>
                                <table>
                                    <tr>
                                        <th>LOT_ID</th><th>MODEL_NO</th><th>DEPARTMENT</th><th>eqp_id</th><th>port_id</th><th>action_flag</th><th>add_to_sch</th><th>cassette_id</th><th>sort_flag</th><th>op_id</th>
                                    </tr>
                                    <tr>
                                        <td><asp:TextBox ID="TextBox_DQ_F_LOT_ID" runat="server" style="width:6vw;"></asp:TextBox></td>
                                        <td><asp:TextBox ID="TextBox_DQ_F_MODEL_NO" runat="server" style="width:6vw;"></asp:TextBox></td>
                                        <td><asp:TextBox ID="TextBox_DQ_F_DEPARTMENT" runat="server" style="width:6vw;"></asp:TextBox></td>
                                        <td><asp:TextBox ID="TextBox_DQ_F_eqp_id" runat="server" style="width:6vw;"></asp:TextBox></td>
                                        <td><asp:TextBox ID="TextBox_DQ_F_port_id" runat="server" style="width:6vw;">B1</asp:TextBox></td>
                                        <td><asp:TextBox ID="TextBox_DQ_F_action_flag" runat="server" style="width:6vw;">D</asp:TextBox></td>
                                        <td><asp:TextBox ID="TextBox_DQ_F_add_to_sch" runat="server" style="width:6vw;">N</asp:TextBox></td>
                                        <td><asp:TextBox ID="TextBox_DQ_F_cassette_id" runat="server" style="width:6vw;"></asp:TextBox></td>
                                        <td><asp:TextBox ID="TextBox_DQ_F_sort_flag" runat="server" style="width:6vw;">Y</asp:TextBox></td>
                                        <td><asp:TextBox ID="TextBox_DQ_F_op_id" runat="server" style="width:6vw;"></asp:TextBox></td>
                                    </tr>
                                </table>
                            </div>
                            <div><asp:Button ID="Button_DQ_WS_Send" runat="server" Text="Que Submit" CssClass="button" style="height:25px;" OnClick="Button_DQ_WS_Send_Click" /> X <asp:TextBox ID="TextBox_DQ_F_RPT" runat="server" style="width:6vw;">10</asp:TextBox></div>
                            

                            <div>Batch In/Out</div>
                            <div><asp:Button ID="Button_BIO_TEST_Send" runat="server" Text="Batch Submit" CssClass="button" style="height:25px;" OnClick="Button_BIO_TEST_Send_Click" /></div>
                            
                        </div>

                        <!-- ★★ 進階功能 ★★ -->
                        <div id="tab_Advance_Function" class="tab-inner" style=" margin:auto; display:none;">
                            <div style="display: flex;">
                                <div id="div_Advance_Function_Nav" style="margin-right:.5%;border: 1px #BCBCBC solid; border-radius: 5px;">
                                    <table style="margin: 5% auto;">
                                        <tr><td><input type="button" id="btn_Advance_Batch_InOut_Dashboard" name="btn_Advance" onclick="Advance_Button_Clicked_Effect('btn_Advance_Batch_InOut_Dashboard');SUB_ADVANCE_IFRAME_OPEN('iframe_Advance_Function','Web_Service_Auto_Batch_InOut_Control_Table.aspx?<%=BIO_Auto_Dashboard_Button_parameter %>')" class="button" value="Batch In/Out Dashboard ➜" /></td></tr>
                                        <tr><td><input type="button" id="btn_Advance_Future_Hold_WQC_X_Release_On_1235_Dashboard" name="btn_Advance" onclick="Advance_Button_Clicked_Effect('btn_Advance_Future_Hold_WQC_X_Release_On_1235_Dashboard');SUB_ADVANCE_IFRAME_OPEN('iframe_Advance_Function','Web_Service_Auto_Future_Hold_WQC_X_Release_On_1235_Control_Table.aspx?<%=BIO_Auto_Dashboard_Button_parameter %>')" class="button" value="Future Hold WQC X Dashboard ➜" /></td></tr>
                                        <tr><td><input type="button" id="btn_Advance_AllFilmBank_To_RW" name="btn_Advance" onclick="Advance_Button_Clicked_Effect('btn_Advance_AllFilmBank_To_RW');SUB_ADVANCE_IFRAME_OPEN('iframe_Advance_Function','Web_Crawler_Auto_AllFilmBank_To_Rework_Interface.aspx?<%=MC_Auto_AllFilmBank_Button_parameter %>')" class="button" value="FilmBank to Rework ➜" /></td></tr>
                                        <tr><td><input type="button" id="btn_Advance_KSR_Ultra" name="btn_Advance" onclick="Advance_Button_Clicked_Effect('btn_Advance_KSR_Ultra');SUB_ADVANCE_IFRAME_OPEN('iframe_Advance_Function','http://10.30.163.11:8087/MFG/AR/KSR_Ultra/KSR_Ultra.aspx?<%=KU_Auto_KSR_Ultra_Button_parameter %>')" class="button" value="KSR Ultra ➜" /><a href="http://10.30.163.11:8087/MFG/AR/KSR_Ultra/KSR_Ultra.aspx?<%=KU_Auto_KSR_Ultra_Button_parameter %>" target="_blank"><img src="img/new_open.png" title="另開新視窗" style="width:20px;vertical-align: sub;" /></a></td></tr>
                                        <tr><td><input type="button" id="btn_Advance_Bank_Clean" name="btn_Advance" onclick="Advance_Button_Clicked_Effect('btn_Advance_Bank_Clean');SUB_ADVANCE_IFRAME_OPEN('iframe_Advance_Function','Web_Service_Auto_Bank_Clean_Interface.aspx?<%=BC_Auto_Bank_Clean_Button_parameter %>')" class="button" value="Bank Clean ➜" /></td></tr>
                                        <%--<tr><td><input type="button" id="btn_Advance_Rework" name="btn_Advance" onclick="Advance_Button_Clicked_Effect('btn_Advance_Rework');SUB_ADVANCE_IFRAME_OPEN('iframe_Advance_Function','Web_Service_Rework.aspx?<%=BC_Auto_Bank_Clean_Button_parameter %>')" class="button" value="Rework ➜" /></td></tr>--%>
                                        <tr><td><input type="button" id="btn_Advance_1205_QS_Setting" name="btn_Advance" onclick="Advance_Button_Clicked_Effect('btn_Advance_1205_QS_Setting');SUB_ADVANCE_IFRAME_OPEN('iframe_Advance_Function','Web_Service_Auto_1205_Quit_Smapling_Setting.aspx?<%=BC_Auto_Bank_Clean_Button_parameter %>')" class="button" value="1205 Quit Sampling Setting ➜" /></td></tr>
                                        <tr><td><input type="button" id="btn_Advance_ReworkCode_AOI_Mapping" name="btn_Advance" onclick="Advance_Button_Clicked_Effect('btn_Advance_ReworkCode_AOI_Mapping');SUB_ADVANCE_IFRAME_OPEN('iframe_Advance_Function','Web_Service_Rework_Code_AOI_Folder_Mapping.aspx?<%=BC_Auto_Bank_Clean_Button_parameter %>')" class="button" value="Rework & AOI Folder Mapping ➜" /></td></tr>
                                        <tr><td><input type="button" id="btn_Advance_Customize_Rule_Dashboard" name="btn_Advance" onclick="Advance_Button_Clicked_Effect('btn_Advance_Customize_Rule_Dashboard');SUB_ADVANCE_IFRAME_OPEN('iframe_Advance_Function','Web_Service_Auto_Excute_Customize_Rule_Dashboard.aspx?<%=Auto_Execute_Customize_Rule_Button_parameter %>')" class="button" value="Customize Rule Dashboard ➜" /></td></tr>
                                    </table>
                                </div>
                                <div id="div_Advance_Function_Content" style="width:90%;border: 1px #BCBCBC solid; border-radius: 5px;">
                                    <div id="div_Advance_Function_Content_Tips" style="height:85vh;display: flex; justify-content:center;align-items: center;font-size: xxx-large;"><font>↖ 請由左側開啟功能</font></div>
                                    <iframe id="iframe_Advance_Function" src="" width="100%" style="display:none; height:85vh;" frameborder="0" scrolling="yes" ></iframe>
                                </div>
                            </div>
                        </div>

                         <!-- ★★Eqp Status Change ★★ -->  <!--251210新增-->
                        <div id="tab_Eqp_Status_Change" class="tab-inner" style="margin:auto; display:none;">
                            <!-- Select Pool -->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Select Pool</div>
                                <div class="div_Card_2_Body">
                                    <asp:UpdatePanel ID="UpdatePanel_EQP_Pool" runat="server" UpdateMode="Conditional">
                                        <ContentTemplate>
                                            <!-- 搜尋導航欄 -->
                                            <div id="div_Eqp_Status_Change_Nav">
                                                <table cellpadding="4px" class="table_Nav">
                                                    <tr>
                                                        <th>Bay Area</th>
                                                        <th>
                                                            <asp:DropDownList ID="DropDownList_BayArea" runat="server" CssClass="dropdownlist" style="width:99%;" AutoPostBack="True" OnSelectedIndexChanged="DropDownList_BayArea_SelectedIndexChanged" />
                                                        </th>
                                                        <th>
                                                            <asp:Button ID="Button_EQP_Query" runat="server" Text="Query" CssClass="button" style="width:50px;height:30px;" OnClick="Button_EQP_Status_Query_Click" />
                                                        </th>
                                                    </tr>
                                                </table>
                                            </div>
                                            <div style="margin: 0.5vh auto 0.5vh;text-align:start;">
                                                共 <asp:Label ID="Label_EQP_Pool_Count" runat="server" Text="0"></asp:Label> 筆
                                            </div>

                                            <!-- 內容主表 -->
                                            <div id="div_Eqp_Status_Change_Pool" style="border: 0.1px solid gray;min-height: 550px;">
                                                <%=div_EQP_Status_Pool_InnerHTML %>
                                            </div>
                                        </ContentTemplate>
                                        <Triggers>
                                            <asp:AsyncPostBackTrigger ControlID="Button_EQP_Query" />
                                        </Triggers>
                                    </asp:UpdatePanel>
                                </div>
                            </div>

                            <!-- Candidate Pool -->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Candidate Pool</div>
                                <div class="div_Card_2_Body">
                                    <div>
                                        <table cellpadding="4px" class="table_Nav" style="margin: inherit;">
                                            <tr>
                                                <th>已選設備 / 共 : <asp:Label ID="Label_EQP_Candidate_Count" runat="server" Text="0"></asp:Label> 筆</th>
                                            </tr>
                                        </table>
                                        <div id="div_EQP_Status_Candidate" style="border: 0.1px solid gray;min-height:355px;" runat="server"></div>
                                    </div>
                                </div>
                            </div>

                            <!-- Web Service 操作 -->
                            <div class="div_Card_2">
                                <div class="div_Card_2_Title">Web Service 操作</div>
                                <div class="div_Card_2_Body">
                                    <asp:UpdatePanel ID="UpdatePanel_EQP_WebService" runat="server" UpdateMode="Conditional">
                                        <ContentTemplate>
                                            <table cellpadding="4px" style="text-align:start;font-size:medium;">
                                                <tr>
                                                    <th><label style="color:red;">*</label> New Eqp Status</th>
                                                    <td colspan="2">
                                                        <asp:RadioButtonList ID="Radio_EQP_NewStatus" runat="server" RepeatDirection="Horizontal">
                                                            <asp:ListItem Value="1000">Run</asp:ListItem>
                                                            <asp:ListItem Value="2000">IDLE</asp:ListItem>
                                                            <asp:ListItem Value="3000">TEST</asp:ListItem>
                                                            <asp:ListItem Value="4000">DOWN</asp:ListItem>
                                                            <asp:ListItem Value="4800">Shoot</asp:ListItem>
                                                            <asp:ListItem Value="5000">DMQC</asp:ListItem>
                                                            <asp:ListItem Value="6000">PM</asp:ListItem>
                                                        </asp:RadioButtonList>
                                                    </td>
                                                </tr>
                                                <tr>
                                                    <th><label style="color:red;">*</label> Comment</th>
                                                    <td>
                                                        <asp:TextBox ID="TextBox_EQP_Comment" runat="server" CssClass="TextBox_Under" Width="300px" />
                                                    </td>
                                                    <td>
                                                        <input id="btn_EQP_Status_Submit" runat="server" type="submit" class="button" value="Submit" onclick="return WS_Submit_Send_Check('EQP_STATUS_CHANGE')" />
                                                    </td>
                                                </tr>
                                            </table>
                                            <hr />
                                            <ul style="text-align:start;list-style-type:auto;font-size:medium;">
                                                <li>請選擇設備並指定新狀態。</li>
                                                <li>每次僅可操作同一狀態。</li>
                                                <li>備註為必填欄位。</li>
                                            </ul>
                                            <asp:HiddenField ID="HiddenField_EQP_NewStatus" runat="server" Value="" />
                                            <asp:HiddenField ID="HiddenField_EQP_Comment" runat="server" Value="" />
                                            <asp:HiddenField ID="HiddenField_EQP_Candidate_InnerHTML" runat="server" OnValueChanged="HiddenField_EQP_Candidate_InnerHTML_ValueChanged" />
                                        </ContentTemplate>
                                        <Triggers>
                                            <asp:AsyncPostBackTrigger ControlID="HiddenField_EQP_Candidate_InnerHTML" />
                                        </Triggers>
                                    </asp:UpdatePanel>
                                </div>
                            </div>

                        </div>


                
                <asp:UpdateProgress ID="UpdateProgress_Main" runat="server" AssociatedUpdatePanelID="UpdatePanel_Main" DisplayAfter="0">
                    <ProgressTemplate>
                        <!--灰色遮罩-->
                        <div id="div_Main_Content_Mask" runat="server" style="position: fixed;  width: 100%; height: 100%; top: 0px;z-index:998;text-align: center;line-height: 100; background-color:Gray;opacity:0.5;">
                            <asp:Image ID="Image_Main_Loading" runat="server" style="object-fit: contain;width: 20vw;" loop="infinite" />
                        </div>
                    </ProgressTemplate>
                </asp:UpdateProgress>

            </ContentTemplate>
        </asp:UpdatePanel>

        <!--灰色遮罩-->
        <div id="div_Main_Content_Mask_2" runat="server" style="position: fixed; width:100%; height: 100%; top: 0px; left: 0px;z-index:998;text-align: center;line-height: 100; background-color:Gray;opacity:0.5;display:none;">
            <asp:Image ID="Image_Main_Loading2" runat="server" style="object-fit: contain;width: 20vw;" loop="infinite" />
        </div>

        <!--浮動子介面(小)-->
        <div id="div_SubPage_View" runat="server" style="position: fixed; top:15%; left:20%; width:60%; height:auto;z-index:999; background-color:White; border-radius: 5px;display:none;">
            <div style=" margin:2.5% 1% 2.5% 1%; width:98%; height:620px; "><iframe id="iframe_SubPage_View" src="" width="100%" height="100%" frameborder="0" scrolling="yes"></iframe></div>
            <div style=" position:absolute; top:2%; right:1%;"><img src="img/close.png" alt="關閉 / Close" style="width:16px;" onmousemove="this.style.cursor='pointer';" onmouseout="this.style.cursor='default';" onclick="SUB_PAGE_ClOSE('div_SubPage_View')" /></div>
        </div>

        <!--浮動子介面(大)-->
        <div id="div_Big_SubPage_View" runat="server" style="position: fixed; top:5%; left:8%; width:85%; height:90%;z-index:999; background-color:White; border-radius: 5px;display:none;">
            <div style=" margin:2.5% 1% 2.5% 1%; width:98%; height:92%; "><iframe id="iframe_Big_SubPage_View" src="" width="100%" height="100%" frameborder="0" scrolling="yes"></iframe></div>
            <div style=" position:absolute; top:2%; right:1%;"><img src="img/close.png" alt="關閉 / Close" style="width:16px;" onmousemove="this.style.cursor='pointer';" onmouseout="this.style.cursor='default';" onclick="SUB_BIG_PAGE_ClOSE('div_Big_SubPage_View')" /></div>
        </div>

        <!--浮動子介面(更大)-->
        <div id="div_Bigger_SubPage_View" runat="server" style="position: fixed; top:5%; left:1.5%; width:97%; height:90%;z-index:999; background-color:White; border-radius: 5px;display:none;">
            <div style=" margin:2.5% 1% 2.5% 1%; width:98%; height:92%; "><iframe id="iframe_Bigger_SubPage_View" src="" width="100%" height="100%" frameborder="0" scrolling="yes"></iframe></div>
            <div style=" position:absolute; top:2%; right:1%;"><img src="img/close.png" alt="關閉 / Close" style="width:16px;" onmousemove="this.style.cursor='pointer';" onmouseout="this.style.cursor='default';" onclick="SUB_BIGGER_PAGE_ClOSE('div_Bigger_SubPage_View')" /></div>
        </div>

        <div style="text-align:center; font-size:smaller;margin: auto auto 0.5%;">Copyright © 2025 ML6BM3. All Rights Reserved.</div>

    </form>
</body>
</html>

<script type="text/javascript">
    // Onclick 切換效果
    function Selector_Click(ul_id) {
        //////////////// 這段 處理 各分頁 激活效果 ////////////////
        var list = document.getElementsByClassName('tab-inner');

        for (var i = 0; i < list.length; i++) {

            var index_id = document.getElementsByClassName('tab-inner')[i].id;

            document.getElementById(index_id).style.display = "none";

            if (index_id.indexOf(ul_id) >= 0) {
                document.getElementById(index_id).style.display = null;
            }
        }

        // 特別處理 iframe 載入
        if (ul_id == "tab_Auto_Job") {
            if (document.getElementById('iframe_AJMC').src.indexOf('Web_Service_Fully_Auto_Job_Monitor_Center.aspx') <= -1)
            {
                // 監聽 iframe 的 load 事件
                iframe_Loading_Add_Loading_Event('iframe_AJMC');

                document.getElementById('iframe_AJMC').src = "Web_Service_Fully_Auto_Job_Monitor_Center.aspx";
                //document.getElementById('iframe_AJMC').src = "http://10.30.163.11:8087/MFG/AR/AR_Automation_OPI/Web_Service_Fully_Auto_Job_Monitor_Center.aspx";
            }
        }
    }

    // 監聽 iframe 的 load 事件
    function iframe_Loading_Add_Loading_Event(iframe_id) {
        document.getElementById('div_Main_Content_Mask_2').style.display = "";
        var iframe = document.getElementById(iframe_id);
        iframe.addEventListener('load', function () {
            document.getElementById('div_Main_Content_Mask_2').style.display = "none";
        });
    }
</script>
<script type="text/javascript">

    // 網頁預載 Function
    $(function () {

        // 模擬 Excel 各個 Sheet 分頁 ，切換的效果
        var $li = $('ul.tab-title li');
        $($li.eq(<%=index_page%>).addClass('active').find('a').attr('href')).siblings('.tab-inner').hide();

        $li.click(function () {
            $($(this).find('a').attr('href')).show().siblings('.tab-inner').hide();
            $(this).addClass('active').siblings('.active').removeClass('active');
        });

        // 拖動視窗 (Batch In/Out)
        $("#draggable").draggable({ containment: "parent" });

        // 日曆
        Sys.WebForms.PageRequestManager.getInstance().add_pageLoaded(function (evt, args) {
            $("#TextBox_LH_FH_Start").datepicker();
            $("#TextBox_LH_FH_End").datepicker();
            $("#TextBox_HIS_Start").datepicker();
            $("#TextBox_HIS_End").datepicker();
            $.datepicker.setDefaults({
                dateFormat: "yy-mm-dd",
                changeMonth: true
            })
        });

        // 鍵盤事件 - 用於關閉 額外的子視窗
        document.addEventListener('keydown', function (event) {
            if (event.keyCode === 27) {
                SUB_PAGE_ClOSE('div_SubPage_View');
                SUB_BIG_PAGE_ClOSE('div_Big_SubPage_View');
                SUB_BIGGER_PAGE_ClOSE('div_Bigger_SubPage_View');
            }
        });
    });

    function Body_Load_Event() {

        // 自動登出 倒數計時 顯示
        var Countdown_Second_Logout = $find("Timer_Auto_Logout")._interval;

        Show_Auto_Logout_Countdown(Countdown_Second_Logout / 1000);

        // 自動刷新 倒數計時 顯示
        var Countdown_Second_Refresh = $find("Timer_Page_Auto_Refresh")._interval;

        Show_Auto_Refresh_Countdown(Countdown_Second_Refresh / 1000);
    }

    function parseCookie() {
        var cookieObj = {};
        var cookieAry = document.cookie.split(';');
        var cookie;

        for (var i = 0, l = cookieAry.length; i < l; ++i) {
            cookie = jQuery.trim(cookieAry[i]);
            cookie = cookie.split('=');
            cookieObj[cookie[0]] = cookie[1];
        }

        return cookieObj;
    }

    function getCookieByName(name) {
        var value = parseCookie()[name];
        if (value) {
            value = decodeURIComponent(value);
        }

        return value;
    }

    // 自動登出 倒數計時 顯示
    function Show_Auto_Logout_Countdown(L_Countdown_Second)
    {
        var L_Countdown_Second = L_Countdown_Second - 1;

        var hr = Math.floor(L_Countdown_Second / 3600);
        var min = Math.floor((L_Countdown_Second - (hr * 3600)) / 60);
        var sec = parseInt(L_Countdown_Second - (hr * 3600) - (min * 60));

        if (hr < 10) { hr = '0' + hr; }

        if (min < 10){min = '0' + min;}

        if (sec < 10){sec = '0' + sec;}

        document.getElementById('div_show_auto_logout_countdown').innerHTML = hr + ' : ' + min + ' : ' + sec;

        setTimeout('Show_Auto_Logout_Countdown(' + L_Countdown_Second + ')', 1000);
    }

    // 自動刷新 倒數計時 顯示
    function Show_Auto_Refresh_Countdown(R_Countdown_Second) {
        var R_Countdown_Second = R_Countdown_Second - 1;

        var hr = Math.floor(R_Countdown_Second / 3600);
        var min = Math.floor((R_Countdown_Second - (hr * 3600)) / 60);
        var sec = parseInt(R_Countdown_Second - (hr * 3600) - (min * 60));

        if (hr < 10) { hr = '0' + hr; }

        if (min < 10) { min = '0' + min; }

        if (sec < 10) { sec = '0' + sec; }

        document.getElementById('div_show_auto_refresh_countdown').innerHTML = hr + ' : ' + min + ' : ' + sec;

        setTimeout('Show_Auto_Refresh_Countdown(' + R_Countdown_Second + ')', 1000);
    }

    // 限制 只能輸入 數字
    function isNumberKey(evt) {
        var charCode = (evt.which) ? evt.which : event.keyCode;
        if (charCode < 48 || charCode > 57)
            return false;
        else
            return true;
    }

    // 開啟 點擊次數 統計 網頁
    function onclick_web_click_statistic() {
        var parentPageName = window.location.pathname.split('/').pop();
        SUB_BIG_PAGE_OPEN("http://10.30.163.11:8087/MFG/M3/Web_Click_Statistic/Web_Click_Statistic.aspx?parentUrl=" + encodeURIComponent(parentPageName));
    }

    // TextBox 點擊自動清空
    function textbox_Onclick_Clear(index_Element_ID)
    {
        document.getElementById(index_Element_ID).value = "";
    }

    // 各分頁 最終 送出 WS 命令前 必填欄位確認
    // 判斷是否要 submit
    function WS_Submit_Send_Check(Caller_Element_ID) {

        // Release Hold
        // Release Hold Note Check
        if (Caller_Element_ID == 'RLS_HOLD') {
            var index_RLS_Hold_Note = document.getElementById('TextBox_RLS_Hold_Not').value;

            var index_RLS_Candidate_Table = document.getElementById('table_RLS_Candidate');

            if (index_RLS_Candidate_Table.rows.length > 1) {

                if (index_RLS_Hold_Note.length > 0) {

                    // 紀錄 Release Comment
                    document.getElementById('HiddenField_RLS_Comment').value = index_RLS_Hold_Note;

                    // 紀錄 Candiate Table InnerHTML
                    // 最後面加入 時間 當作亂數 --> 迫使 On Value Change 必定觸發
                    document.getElementById('HiddenField_RLS_Candiate_InnerHTML').value = index_RLS_Candidate_Table.innerHTML + "_@_" + Date.now();

                    // 恢復預設值
                    {
                        // 取用 Pool 的標頭欄位
                        var RLS_Pool_Columns_InnerHTML = document.getElementById('tr_RLS_Columns').innerHTML;

                        var RLS_Candidate_InnerHTML = "";

                        RLS_Candidate_InnerHTML += "<table id=\"table_RLS_Candidate\" class=\"table_fixed\" >";

                        // 加入標頭
                        RLS_Candidate_InnerHTML += "<thead>" + RLS_Pool_Columns_InnerHTML + "</thead>";

                        document.getElementById('div_Release_Hold_Candidate').innerHTML = RLS_Candidate_InnerHTML;

                        document.getElementById('TextBox_RLS_Hold_Not').value = "";
                    }

                    return true;
                }
                else {
                    alert('請輸入 Release Hold Note');
                    return false;
                }
            }
            else {
                alert('Release Hold 已選清單 為空，請選擇');
                return false;
            }
        }
        // Lot Hold
        else if (Caller_Element_ID == 'LOT_HOLD')
        {
            var index_LH_Hold_Note = document.getElementById('TextBox_LH_Hold_Not').value;

            var index_LH_Hold_Dept = document.getElementById('DropDownList_LH_DEPT').value;

            var index_LH_FH_Candidate_Table = document.getElementById('table_LH_FH_Candidate');

            if (index_LH_FH_Candidate_Table.rows.length > 1) {
                if (index_LH_Hold_Note.length > 0) {
                    if (index_LH_Hold_Dept != "-") {

                        // 紀錄 Lot Hold Comment
                        document.getElementById('HiddenField_LH_Comment').value = index_LH_Hold_Note;

                        // 紀錄 Candiate Table InnerHTML
                        // 最後面加入 時間 當作亂數 --> 迫使 On Value Change 必定觸發
                        document.getElementById('HiddenField_LH_Candiate_InnerHTML').value = index_LH_FH_Candidate_Table.innerHTML + "_@_" + Date.now();

                        // 恢復預設值
                        {
                            // 取用 Pool 的標頭欄位
                            var LH_FH_Pool_Columns_InnerHTML = document.getElementById('tr_LH_FH_Columns').innerHTML;

                            var LH_FH_Candidate_InnerHTML = "";

                            LH_FH_Candidate_InnerHTML += "<table id=\"table_LH_FH_Candidate\" class=\"table_fixed\" >";

                            // 加入標頭
                            LH_FH_Candidate_InnerHTML += "<thead>" + LH_FH_Pool_Columns_InnerHTML + "</thead>";

                            document.getElementById('div_LH_FH_Candidate').innerHTML = LH_FH_Candidate_InnerHTML;

                            document.getElementById('TextBox_LH_Hold_Not').value = "";
                        }

                        return true;
                    }
                    else {
                        alert('請先選擇 部門');
                        return false;
                    }
                }
                else {
                    alert('請輸入 Lot Hold Note');
                    return false;
                }
            }
            else {
                alert('Lot Hold / Future Hold 已選清單 為空，請選擇');
                return false;
            }
        }
        // Future Hold
        else if (Caller_Element_ID == 'FUTURE_HOLD')
        {
            var index_FH_Hold_Note = document.getElementById('TextBox_FH_Hold_Not').value;

            var index_FH_Hold_Dept = document.getElementById('DropDownList_FH_DEPT').value;

            var index_FH_OP_SQE = document.getElementById('TextBox_FH_Hold_OP_SEQ').value;

            var index_LH_FH_Candidate_Table = document.getElementById('table_LH_FH_Candidate');

            if (index_LH_FH_Candidate_Table.rows.length > 1) {
                if (index_FH_Hold_Note.length > 0) {
                    if (index_FH_Hold_Dept != "-") {
                        if (index_FH_OP_SQE.length > 0) {

                            // 紀錄 Future Hold Comment
                            document.getElementById('HiddenField_FH_Comment').value = index_FH_Hold_Note;

                            document.getElementById('HiddenField_FH_OP_SEQ').value = index_FH_OP_SQE;

                            // 紀錄 Candiate Table InnerHTML
                            // 最後面加入 時間 當作亂數 --> 迫使 On Value Change 必定觸發
                            document.getElementById('HiddenField_FH_Candiate_InnerHTML').value = index_LH_FH_Candidate_Table.innerHTML + "_@_" + Date.now();

                            // 恢復預設值
                            {
                                // 取用 Pool 的標頭欄位
                                var LH_FH_Pool_Columns_InnerHTML = document.getElementById('tr_LH_FH_Columns').innerHTML;

                                var LH_FH_Candidate_InnerHTML = "";

                                LH_FH_Candidate_InnerHTML += "<table id=\"table_LH_FH_Candidate\" class=\"table_fixed\" >";

                                // 加入標頭
                                LH_FH_Candidate_InnerHTML += "<thead>" + LH_FH_Pool_Columns_InnerHTML + "</thead>";

                                document.getElementById('div_LH_FH_Candidate').innerHTML = LH_FH_Candidate_InnerHTML;

                                document.getElementById('TextBox_FH_Hold_Not').value = "";

                                document.getElementById('TextBox_FH_Hold_OP_SEQ').value = "";

                                document.getElementById('HiddenField_FH_Candiate_Abbr').value = "";

                                document.getElementById('GV_Future_Hold_Route_Preview').remove();
                            }

                            return true;
                        } else {
                            alert('請先輸入站點');
                            return false;
                        }
                    }
                    else {
                        alert('請先選擇 部門');
                        return false;
                    }
                }
                else {
                    alert('請輸入 Future Hold Note');
                    return false;
                }
            }
            else {
                alert('Lot Hold / Future Hold 已選清單 為空，請選擇');
                return false;
            }
        }
        // Change Lot Priority
        else if (Caller_Element_ID == 'CHANGE_LOT_PRIORITY')
        {
            var index_CLP_Note = document.getElementById('TextBox_CLP_Not').value;

            var index_CLP_Candidate_Table = document.getElementById('table_LH_FH_Candidate');

            if (index_CLP_Candidate_Table.rows.length > 1) {

                // 紀錄 Change Lot Priority
                document.getElementById('HiddenField_CLP_Comment').value = index_CLP_Note;

                // 紀錄 Candiate Table InnerHTML
                // 最後面加入 時間 當作亂數 --> 迫使 On Value Change 必定觸發
                document.getElementById('HiddenField_CLP_Candiate_InnerHTML').value = index_CLP_Candidate_Table.innerHTML + "_@_" + Date.now();

                // 恢復預設值
                {
                    // 取用 Pool 的標頭欄位
                    var LH_FH_Pool_Columns_InnerHTML = document.getElementById('tr_LH_FH_Columns').innerHTML;

                    var LH_FH_Candidate_InnerHTML = "";

                    LH_FH_Candidate_InnerHTML += "<table id=\"table_LH_FH_Candidate\" class=\"table_fixed\" >";

                    // 加入標頭
                    LH_FH_Candidate_InnerHTML += "<thead>" + LH_FH_Pool_Columns_InnerHTML + "</thead>";

                    document.getElementById('div_LH_FH_Candidate').innerHTML = LH_FH_Candidate_InnerHTML;

                    document.getElementById('TextBox_CLP_Not').value = "";
                }

                return true;
            }
            else {
                alert('Lot Hold / Future Hold 已選清單 為空，請選擇');
                return false;
            }
        }
        // Quit Sampling
        else if (Caller_Element_ID == 'Quit_Sampling') {
            var index_QS_Note = document.getElementById('TextBox_QS_Not').value;

            var index_QS_Candidate_Table = document.getElementById('table_QS_Candidate');

            if (index_QS_Candidate_Table.rows.length > 1) {

                if (index_QS_Note.length > 0) {

                    // 紀錄 Quit Sampling Note
                    document.getElementById('HiddenField_QS_Comment').value = index_QS_Note;

                    // 紀錄 Candiate Table InnerHTML
                    // 最後面加入 時間 當作亂數 --> 迫使 On Value Change 必定觸發
                    document.getElementById('HiddenField_QS_Candiate_InnerHTML').value = index_QS_Candidate_Table.innerHTML + "_@_" + Date.now();

                    // 恢復預設值
                    {
                        // 取用 Pool 的標頭欄位
                        var QS_Pool_Columns_InnerHTML = document.getElementById('tr_QS_Columns').innerHTML;

                        var QS_Candidate_InnerHTML = "";

                        QS_Candidate_InnerHTML += "<table id=\"table_QS_Candidate\" class=\"table_fixed\" >";

                        // 加入標頭
                        QS_Candidate_InnerHTML += "<thead>" + QS_Pool_Columns_InnerHTML + "</thead>";

                        document.getElementById('div_QS_Candidate').innerHTML = QS_Candidate_InnerHTML;

                        document.getElementById('TextBox_QS_Not').value = "";
                    }

                    return true;
                } else {
                    alert('請輸入 Quit Sampling Note');
                    return false;
                }
            }
            else {
                alert('Lot Hold / Future Hold 已選清單 為空，請選擇');
                return false;
            }
        }
        // Batch In/Out
        else if (Caller_Element_ID == 'Batch_In_Out') {
            var index_BIO_Note = document.getElementById('TextBox_BIO_Not').value;

            var index_BIO_Candidate_Table = document.getElementById('table_BIO_Candidate');

            if (index_BIO_Candidate_Table.rows.length > 1) {

                if (index_BIO_Note.length > 0) {

                    // 紀錄 Comment
                    document.getElementById('HiddenField_BIO_Comment').value = index_BIO_Note;

                    // 紀錄 Candiate Table InnerHTML
                    // 最後面加入 時間 當作亂數 --> 迫使 On Value Change 必定觸發
                    document.getElementById('HiddenField_BIO_Candiate_InnerHTML').value = index_BIO_Candidate_Table.innerHTML + "_@_" + Date.now();

                    // 恢復預設值
                    {
                        // 取用 Pool 的標頭欄位
                        var BIO_Pool_Columns_InnerHTML = document.getElementById('tr_BIO_Columns').innerHTML;

                        var BIO_Candidate_InnerHTML = "";

                        BIO_Candidate_InnerHTML += "<table id=\"table_BIO_Candidate\" class=\"table_fixed\" >";

                        // 加入標頭
                        BIO_Candidate_InnerHTML += "<thead>" + BIO_Pool_Columns_InnerHTML + "</thead>";

                        document.getElementById('div_Batch_In_Out_Candidate').innerHTML = BIO_Candidate_InnerHTML;

                        document.getElementById('TextBox_BIO_Not').value = "";
                    }

                    return true;
                }
                else {
                    alert('請輸入 Batch In/Out Note');
                    return false;
                }
            }
            else {
                alert('Batch In/Out 已選清單 為空，請選擇');
                return false;
            }
        }
        // Model Change
        else if (Caller_Element_ID == 'Model_Change')
        {
            var index_MC_Note = document.getElementById('TextBox_MC_Not').value;

            var index_MC_Candidate_Table = document.getElementById('table_MC_Candidate');

            if (index_MC_Candidate_Table.rows.length > 1) {

                var MC_Selected_Abbr = document.getElementById('DropDownList_MC_Candidate_Abbr').value;

                if (MC_Selected_Abbr != "") {
                    // 紀錄 選擇的 Abbr
                    document.getElementById('HiddenField_MC_User_Selected_Abbr').value = MC_Selected_Abbr;

                    // 紀錄 Comment
                    document.getElementById('HiddenField_MC_Comment').value = index_MC_Note;

                    // 紀錄 Candiate Table InnerHTML
                    // 最後面加入 時間 當作亂數 --> 迫使 On Value Change 必定觸發
                    document.getElementById('HiddenField_MC_Candiate_InnerHTML').value = index_MC_Candidate_Table.innerHTML + "_@_" + Date.now();

                    // 恢復預設值
                    {
                        // 取用 Pool 的標頭欄位
                        var MC_Pool_Columns_InnerHTML = document.getElementById('tr_MC_Columns').innerHTML;

                        var MC_Candidate_InnerHTML = "";

                        MC_Candidate_InnerHTML += "<table id=\"table_MC_Candidate\" class=\"table_fixed\" >";

                        // 加入標頭
                        MC_Candidate_InnerHTML += "<thead>" + MC_Pool_Columns_InnerHTML + "</thead>";

                        document.getElementById('div_Model_Change_Candidate').innerHTML = MC_Candidate_InnerHTML;

                        document.getElementById('TextBox_MC_Not').value = "";

                        document.getElementById('HiddenField_MC_Selected_Abbr').value = "";

                        document.getElementById('HiddenField_MC_Selected_Model').value = "";

                        document.getElementById('DropDownList_MC_Candidate_Abbr').innerHTML = null;
                    }

                    return true;
                }
                else {
                    alert('請選擇 Change Abbr。若無 Abbr 表示該 Model 無可 Change Abbr。');
                    return false;
                }
            }
            else {
                alert('Model Change 已選清單 Candidate Pool 為空，請先選擇');
                return false;
            }
        }

        //EQP_STATUS_CHANGE
        else if (Caller_Element_ID == 'EQP_STATUS_CHANGE') {
            var candidateTable = document.getElementById('table_EQP_Candidate');
            if (!candidateTable || candidateTable.rows.length <= 1) {
                alert('EQP Status Change 已選清單為空，請先選擇');
                return false;
            }

            // 取得新狀態
            var newStatusRadio = document.querySelector("input[name='Radio_EQP_NewStatus']:checked");
            if (!newStatusRadio) {
                alert('請選擇新狀態');
                return false;
            }
            var newStatusValue = newStatusRadio.value.trim().toUpperCase();

            // 檢查 Candidate Pool 每一列的 Current Status
            var tbody = candidateTable.getElementsByTagName('tbody')[0];
            for (var r = 0; r < tbody.rows.length; r++) {
                var cells = tbody.rows[r].getElementsByTagName("td");
                if (cells.length >= 4) {
                    var currentStatus = cells[3].innerText.trim().toUpperCase();
                    if (currentStatus === newStatusValue) {
                        alert("請選擇與目前不同的狀態 (Row " + (r + 1) + ")");
                        return false;
                    }
                }
            }

            // 紀錄 Comment
            var eqpComment = document.getElementById('TextBox_EQP_Comment').value;
            document.getElementById('HiddenField_EQP_Comment').value = eqpComment;

            // 紀錄 Candidate Table InnerHTML，加上亂數避免快取
            document.getElementById('HiddenField_EQP_Candidate_InnerHTML').value =
                candidateTable.innerHTML + "_@_" + Date.now();

            // 恢復預設值
            var EQP_Pool_Columns_InnerHTML = document.getElementById('tr_EQP_Columns').innerHTML;
            var EQP_Candidate_InnerHTML = "<table id=\"table_EQP_Candidate\" class=\"table_fixed\"><thead>" + EQP_Pool_Columns_InnerHTML + "</thead>";
            document.getElementById('div_EQP_Status_Candidate').innerHTML = EQP_Candidate_InnerHTML;
            document.getElementById('TextBox_EQP_Comment').value = "";

            return true;
        }


        else
        {
            return false;
        }

    }

    // 匯出 Excel 
    function ExportExcel(index_HiddenField_Id, index_File_Name) {
        var html = '<meta http-equiv="content-type" content="application/vnd.ms-excel; charset=UTF-8" />';

        html += document.getElementById(index_HiddenField_Id).value + '';

        var link = document.createElement("a");

        document.body.appendChild(link);

        var nd = new Date();

        link.download = index_File_Name + "_" + nd.getFullYear() + "_" + (nd.getMonth() + 1) + "_" + nd.getDate() + "_" + nd.getHours() + "_" + nd.getMinutes() + "_" + nd.getSeconds() + ".xls";

        link.href = 'data:application/vnd.ms-excel,' + encodeURIComponent(html);

        link.click();
    }

    // 收合效果(jQuery效果)
    // 摺疊 / 展開(上下)
    function Fold_Unfold(index_div_id, index_img_id) {

        var Fold_Or_Not;

        var index_id = "#" + index_div_id;

        $(index_id).slideToggle('3500');

        if (document.getElementById(index_img_id).innerHTML.indexOf('收合-') > -1) {
            document.getElementById(index_img_id).innerHTML = '展開+';
            Fold_Or_Not = true;
        } else {
            document.getElementById(index_img_id).innerHTML = '收合-';
            Fold_Or_Not = false;
        }

        // 其他連動事件
        // Batch In / Out Real Time 紀錄 浮動視窗 收合/展開
        // 停止或繼續 自動更新
        if (index_div_id.indexOf('div_BIO_Real_Time_His_Table_Content') > -1)
        {
            if (Fold_Or_Not) {
                BIO_Real_Time_Auto_Refresh_On_Or_Off("OFF");
            } else {
                BIO_Real_Time_Auto_Refresh_On_Or_Off("ON");
            }
        }
    }

    // 按鈕被點選效果
    function Advance_Button_Clicked_Effect(btn_id)
    {
        var adv_btn_list = document.getElementsByName('btn_Advance');

        for (var a = 0; a < adv_btn_list.length; a++)
        {
            var this_btn = document.getElementById(adv_btn_list[a].id);

            this_btn.removeAttribute("style"); // 移除屬性

            this_btn.className = "button";  // 重新套入 Class

            // 被點選按鈕，用 Hover 呈現
            if (adv_btn_list[a].id == btn_id)
            {
                this_btn.style.backgroundColor = '#0785BB';
                this_btn.style.color = 'white';
                this_btn.style.border = '1px solid white';
            }
        }
    }
</script>
<script type="text/javascript">

    //// 小 ////
    // 子頁面開啟
    function SUB_PAGE_OPEN(index_url) {
        document.getElementById('iframe_SubPage_View').src = index_url;
        document.getElementById('div_Main_Content_Mask_2').style.display = "inline";
        document.getElementById('div_SubPage_View').style.display = "inline";
        document.getElementById('form1').style.overflowY = "hidden";
    }

    // 子頁面關閉
    function SUB_PAGE_ClOSE(index_SubPage) {
        document.getElementById('iframe_SubPage_View').src = "";
        document.getElementById('div_Main_Content_Mask_2').style.display = "none";
        document.getElementById('div_SubPage_View').style.display = "none";
        document.getElementById('form1').style.overflowY = "";
    }

    //// 大 ////
    // 子頁面開啟
    function SUB_BIG_PAGE_OPEN(index_url) {
        document.getElementById('iframe_Big_SubPage_View').src = index_url;
        document.getElementById('div_Main_Content_Mask_2').style.display = "inline";
        document.getElementById('div_Big_SubPage_View').style.display = "inline";
        document.getElementById('form1').style.overflowY = "hidden";
    }

    // 子頁面關閉
    function SUB_BIG_PAGE_ClOSE(index_SubPage) {
        document.getElementById('iframe_Big_SubPage_View').src = "";
        document.getElementById('div_Main_Content_Mask_2').style.display = "none";
        document.getElementById('div_Big_SubPage_View').style.display = "none";
        document.getElementById('form1').style.overflowY = "";
    }

    //// 更大 ////
    // 子頁面開啟
    function SUB_BIGGER_PAGE_OPEN(index_url) {
        document.getElementById('iframe_Bigger_SubPage_View').src = index_url;
        document.getElementById('div_Main_Content_Mask_2').style.display = "inline";
        document.getElementById('div_Bigger_SubPage_View').style.display = "inline";
        document.getElementById('form1').style.overflowY = "hidden";
    }

    // 子頁面關閉
    function SUB_BIGGER_PAGE_ClOSE(index_SubPage) {
        document.getElementById('iframe_Bigger_SubPage_View').src = "";
        document.getElementById('div_Main_Content_Mask_2').style.display = "none";
        document.getElementById('div_Bigger_SubPage_View').style.display = "none";
        document.getElementById('form1').style.overflowY = "";
    }

    // IFRAME 開啟
    function SUB_ADVANCE_IFRAME_OPEN(iframe_id,index_url)
    {
        // 顯示 Iframe
        document.getElementById(iframe_id).style.removeProperty('display');

        // 關閉提示文字
        document.getElementById('div_Advance_Function_Content_Tips').style.display = "none";

        // 監聽 iframe 的 load 事件
        iframe_Loading_Add_Loading_Event(iframe_id);

        document.getElementById(iframe_id).src = index_url;
    }
</script>

<!--Release Hold-->
<script type="text/C#" runat="server" >
    protected void HiddenField_RLS_Candiate_InnerHTML_ValueChanged(object sender, EventArgs e)
    {
        // 拿掉 傳入值 最後的時間亂數 --> 迫使 On Value Change 必定觸發 使用
        Call_Web_Service_Release_Hold(ConvertHTMLTablesToDataTable(HiddenField_RLS_Candiate_InnerHTML.Value.Split(new string[] { "_@_" }, StringSplitOptions.None)[0]),HiddenField_RLS_Comment.Value.Trim());
    }
</script>
<script type="text/javascript">

    // 先用 JS 長出 Candidate 表格
    $(function () {

        // 取用 Pool 的標頭欄位
        var RLS_Pool_Columns_InnerHTML = document.getElementById('tr_RLS_Columns').innerHTML;

        var RLS_Candidate_InnerHTML = document.getElementById('div_Release_Hold_Candidate').innerHTML;

        RLS_Candidate_InnerHTML += "<table id=\"table_RLS_Candidate\" class=\"table_fixed\" >";

        // 加入標頭
        RLS_Candidate_InnerHTML += "<thead>" + RLS_Pool_Columns_InnerHTML + "</thead>";

        document.getElementById('div_Release_Hold_Candidate').innerHTML = RLS_Candidate_InnerHTML;
    });

    // IMG 按鈕新增 事件
    function Release_Hold_Add_To_Candidate_Click(index_hold_id)
    {
        var index_add_count;

        if (typeof (table_RLS_Candidate) != "undefined") {
            index_add_count = parseInt(document.getElementById('table_RLS_Candidate').rows.length);
        }
        else
        {
            index_add_count = 1;
        }

        var index_tr = document.getElementById("tr_RLS_" + index_hold_id).innerHTML;

        // 替換 icon 
        index_tr = index_tr.replace("img/add.png", "img/cancel.png");

        // 替換 點選 事件 (ADD --> 刪除)
        index_tr = index_tr.replace("Release_Hold_Add_To_Candidate_Click('" + index_hold_id + "')", "Release_Hold_Remove_From_Candidate_Click('" + index_add_count + "')");

        var RLS_Candidate_InnerHTML = document.getElementById('div_Release_Hold_Candidate').innerHTML;

        // 判斷是否已經存在
        if (RLS_Candidate_InnerHTML.indexOf("tr_RLS_" + index_hold_id) > -1) {
            alert('已加入候選清單');
        }
        else {
            RLS_Candidate_InnerHTML = RLS_Candidate_InnerHTML.replace("</tr>", "").replace("</tbody>", "").replace("</table>", "");
            RLS_Candidate_InnerHTML += "<tr id='tr_RLS_" + index_hold_id + "'>" + index_tr + "</tr></tbody></table>";
        }

        document.getElementById('div_Release_Hold_Candidate').innerHTML = RLS_Candidate_InnerHTML;

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        Release_Hold_Refresh_Candidate_Remove_JS_index_Row();
    }

    // IMG 按鈕移除 事件
    function Release_Hold_Remove_From_Candidate_Click(index_row) {

        var index_Table = document.getElementById('table_RLS_Candidate');

        // 刪除 該筆資料
        index_Table.deleteRow(parseInt(index_row));

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        Release_Hold_Refresh_Candidate_Remove_JS_index_Row();
    }

    // 更新 候選清單 裡面 移除按鈕對應的 列 數
    function Release_Hold_Refresh_Candidate_Remove_JS_index_Row()
    {
        var index_Table = document.getElementById('table_RLS_Candidate');

        // 更新 第幾筆 資料
        for (var r = 1; r < index_Table.rows.length; r++) {

            var index_Row_InnerHTML = document.getElementById('table_RLS_Candidate').rows[r].innerHTML;

            index_Row_InnerHTML = index_Row_InnerHTML.replace(/Release_Hold_Remove_From_Candidate_Click\('\d'\)/g, "Release_Hold_Remove_From_Candidate_Click('" + r + "')");

            document.getElementById('table_RLS_Candidate').rows[r].innerHTML = index_Row_InnerHTML;
        }

        document.getElementById('lb_RLS_Candidate_Count').innerText = index_Table.rows.length-1;
    }

    // RLS 整批 LOT 加入
    function Release_Hold_ALL_BY_LOT_Add_To_Candidate_Click() {

        // 取得輸入 LOT ID
        var index_lot_id = document.getElementById("textbox_RLS_ALL_BY_LOT").value;

        var index_add_count;

        if (typeof (table_RLS_Candidate) != "undefined") {
            index_add_count = parseInt(document.getElementById('table_RLS_Candidate').rows.length);
        }
        else {
            index_add_count = 1;
        }

        // 取得 相同 LOT_ID 名稱的 資料列
        var index_tr_list = document.getElementsByName("tr_RLS_" + index_lot_id);

        if (index_tr_list.length > 0)
        {
            var repeat_times = 0;

            for (var i = 0; i < index_tr_list.length; i++) {
                var index_tr = index_tr_list[i].innerHTML;

                var index_tr_hold_id = index_tr_list[i].id.replace("tr_RLS_", "");

                // 替換 icon
                index_tr = index_tr.replace("img/add.png", "img/cancel.png");

                // 替換 點選 事件 (ADD --> 刪除)
                index_tr = index_tr.replace("Release_Hold_Add_To_Candidate_Click('" + index_tr_hold_id + "')", "Release_Hold_Remove_From_Candidate_Click('" + index_add_count + "')");

                var RLS_Candidate_InnerHTML = document.getElementById('div_Release_Hold_Candidate').innerHTML;

                // 用 hold id 判斷是否已經存在
                if (RLS_Candidate_InnerHTML.indexOf("tr_RLS_" + index_tr_hold_id) > -1) {
                    repeat_times += 1;
                }
                else {
                    RLS_Candidate_InnerHTML = RLS_Candidate_InnerHTML.replace("</tr>", "").replace("</tbody>", "").replace("</table>", "");
                    RLS_Candidate_InnerHTML += "<tr id='tr_RLS_" + index_tr_hold_id + "'>" + index_tr + "</tr></tbody></table>";
                }

                document.getElementById('div_Release_Hold_Candidate').innerHTML = RLS_Candidate_InnerHTML;
            }

            if (repeat_times > 0) {
                alert("共有" + repeat_times + "筆，已加入候選清單");
            }

            // 清空輸入欄位
            document.getElementById("textbox_RLS_ALL_BY_LOT").value = "";
        }
        else
        {
            alert("查無 LOT_ID");
        }

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        Release_Hold_Refresh_Candidate_Remove_JS_index_Row();
    }

</script>

<!-- Lot Hold And Future Hold And Change Lot Priority -->
<script type="text/C#" runat="server" >
    protected void HiddenField_LH_Candiate_InnerHTML_ValueChanged(object sender, EventArgs e)
    {
        // 拿掉 傳入值 最後的時間亂數 --> 迫使 On Value Change 必定觸發 使用
        Call_Web_Service_LH_Hold(ConvertHTMLTablesToDataTable(HiddenField_LH_Candiate_InnerHTML.Value.Split(new string[] { "_@_" }, StringSplitOptions.None)[0]),HiddenField_LH_Comment.Value.Trim());
    }
        
    protected void HiddenField_FH_Candiate_InnerHTML_ValueChanged(object sender, EventArgs e)
    {
        // 拿掉 傳入值 最後的時間亂數 --> 迫使 On Value Change 必定觸發 使用
        Call_Web_Service_FH_Hold(ConvertHTMLTablesToDataTable(HiddenField_FH_Candiate_InnerHTML.Value.Split(new string[] { "_@_" }, StringSplitOptions.None)[0]),HiddenField_FH_Comment.Value.Trim(),HiddenField_FH_OP_SEQ.Value);
    }

    protected void HiddenField_CLP_Candiate_InnerHTML_ValueChanged(object sender, EventArgs e)
    {
        // 拿掉 傳入值 最後的時間亂數 --> 迫使 On Value Change 必定觸發 使用
        Call_Web_Service_CLP(ConvertHTMLTablesToDataTable(HiddenField_CLP_Candiate_InnerHTML.Value.Split(new string[] { "_@_" }, StringSplitOptions.None)[0]),HiddenField_CLP_Comment.Value.Trim());
    }
</script>
<script type="text/javascript">

    // 先用 JS 長出 Candidate 表格
    $(function (){

        // 取用 Pool 的標頭欄位
        var LH_FH_Pool_Columns_InnerHTML = document.getElementById('tr_LH_FH_Columns').innerHTML;

        var LH_FH_Candidate_InnerHTML = document.getElementById('div_LH_FH_Candidate').innerHTML;

        LH_FH_Candidate_InnerHTML += "<table id=\"table_LH_FH_Candidate\" class=\"table_fixed\" >";

        // 加入標頭
        LH_FH_Candidate_InnerHTML += "<thead>" + LH_FH_Pool_Columns_InnerHTML + "</thead>";

        document.getElementById('div_LH_FH_Candidate').innerHTML = LH_FH_Candidate_InnerHTML;
    });

    // IMG 按鈕新增 事件
    function LH_FH_Add_To_Candidate_Click(index_hold_id) {
        var index_add_count;

        if (typeof (table_LH_FH_Candidate) != "undefined") {
            index_add_count = parseInt(document.getElementById('table_LH_FH_Candidate').rows.length);
        }
        else {
            index_add_count = 1;
        }

        var index_tr = document.getElementById("tr_LH_FH_" + index_hold_id).innerHTML;

        // 替換 icon 
        index_tr = index_tr.replace("img/add.png", "img/cancel.png");

        // 替換 點選 事件 (ADD --> 刪除)
        index_tr = index_tr.replace("LH_FH_Add_To_Candidate_Click('" + index_hold_id + "')", "LH_FH_Remove_From_Candidate_Click('" + index_add_count + "')");

        var LH_FH_Candidate_InnerHTML = document.getElementById('div_LH_FH_Candidate').innerHTML;

        // 判斷是否已經存在
        if (LH_FH_Candidate_InnerHTML.indexOf("tr_LH_FH_" + index_hold_id) > -1) {
            alert('已加入候選清單');
        }
        else {
            LH_FH_Candidate_InnerHTML = LH_FH_Candidate_InnerHTML.replace("</tr>", "").replace("</tbody>", "").replace("</table>", "");
            LH_FH_Candidate_InnerHTML += "<tr id='tr_LH_FH_" + index_hold_id + "'>" + index_tr + "</tr></tbody></table>";
        }

        document.getElementById('div_LH_FH_Candidate').innerHTML = LH_FH_Candidate_InnerHTML;

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        LH_FH_Refresh_Candidate_Remove_JS_index_Row();

        // 更新 候選清單的 Abbr
        FH_Route_ID_Candidate_Abbr_Update();
    }

    // IMG 按鈕移除 事件
    function LH_FH_Remove_From_Candidate_Click(index_row) {

        var index_Table = document.getElementById('table_LH_FH_Candidate');

        // 刪除 該筆資料
        index_Table.deleteRow(parseInt(index_row));

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        LH_FH_Refresh_Candidate_Remove_JS_index_Row();

        // 更新 候選清單的 Abbr
        FH_Route_ID_Candidate_Abbr_Update();
    }

    // 更新 候選清單 裡面 移除按鈕對應的 列 數
    function LH_FH_Refresh_Candidate_Remove_JS_index_Row() {
        var index_Table = document.getElementById('table_LH_FH_Candidate');

        // 更新 第幾筆 資料
        for (var r = 1; r < index_Table.rows.length; r++) {

            var index_Row_InnerHTML = document.getElementById('table_LH_FH_Candidate').rows[r].innerHTML;

            index_Row_InnerHTML = index_Row_InnerHTML.replace(/LH_FH_Remove_From_Candidate_Click\('\d'\)/g, "LH_FH_Remove_From_Candidate_Click('" + r + "')");

            document.getElementById('table_LH_FH_Candidate').rows[r].innerHTML = index_Row_InnerHTML;
        }

        document.getElementById('lb_LH_FH_Candidate_Count').innerText = index_Table.rows.length - 1;
    }

    // 整批 LOT 加入
    function LH_FH_ALL_BY_LOT_Add_To_Candidate_Click() {

        // 取得輸入 LOT ID
        var index_lot_id = document.getElementById("textbox_LH_FH_ALL_BY_LOT").value;

        var index_add_count;

        if (typeof (table_LH_FH_Candidate) != "undefined") {
            index_add_count = parseInt(document.getElementById('table_LH_FH_Candidate').rows.length);
        }
        else {
            index_add_count = 1;
        }

        // 取得 相同 LOT_ID 名稱的 資料列
        var index_tr_list = document.getElementsByName("tr_LH_FH_" + index_lot_id);

        if (index_tr_list.length > 0) {
            var repeat_times = 0;

            for (var i = 0; i < index_tr_list.length; i++) {
                var index_tr = index_tr_list[i].innerHTML;

                var index_tr_hold_id = index_tr_list[i].id.replace("tr_LH_FH_", "");

                // 替換 icon
                index_tr = index_tr.replace("img/add.png", "img/cancel.png");

                // 替換 點選 事件 (ADD --> 刪除)
                index_tr = index_tr.replace("LH_FH_Add_To_Candidate_Click('" + index_tr_hold_id + "')", "LH_FH_Remove_From_Candidate_Click('" + index_add_count + "')");

                var LH_FH_Candidate_InnerHTML = document.getElementById('div_LH_FH_Candidate').innerHTML;

                // 用 hold id 判斷是否已經存在
                if (LH_FH_Candidate_InnerHTML.indexOf("tr_LH_FH_" + index_tr_hold_id) > -1) {
                    repeat_times += 1;
                }
                else {
                    LH_FH_Candidate_InnerHTML = LH_FH_Candidate_InnerHTML.replace("</tr>", "").replace("</tbody>", "").replace("</table>", "");
                    LH_FH_Candidate_InnerHTML += "<tr id='tr_LH_FH_" + index_tr_hold_id + "'>" + index_tr + "</tr></tbody></table>";
                }

                document.getElementById('div_LH_FH_Candidate').innerHTML = LH_FH_Candidate_InnerHTML;
            }

            if (repeat_times > 0) {
                alert("共有" + repeat_times + "筆，已加入候選清單");
            }

            // 清空輸入欄位
            document.getElementById("textbox_LH_FH_ALL_BY_LOT").value = "";
        }
        else {
            alert("查無 LOT_ID");
        }

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        LH_FH_Refresh_Candidate_Remove_JS_index_Row();
    }

    // 更新 候選清單 內的 Abbr，這是用於 Preview 的
    function FH_Route_ID_Candidate_Abbr_Update()
    {
        // 重設
        document.getElementById('HiddenField_FH_Candiate_Abbr').value = "";

        var ctable = document.getElementById('table_LH_FH_Candidate')

        // 表示有資料
        if (ctable.rows.length > 1) {
            // 抓出 Abbr 欄位位置
            var ColumnIndex = -1;
            for (var c = 0; c < ctable.rows[0].cells.length; c++) { if (ctable.rows[0].cells[c].innerHTML == "ABBR_NO") { ColumnIndex = c; break; } }

            // 紀錄 Abbr
            var Candidate_Abbr_List = "";
            for (var r = 1; r < ctable.rows.length; r++) {
                if (Candidate_Abbr_List.indexOf(ctable.rows[r].cells[ColumnIndex].innerHTML) < 0)
                {
                    Candidate_Abbr_List += ctable.rows[r].cells[ColumnIndex].innerHTML + "@";
                }                
            }
            document.getElementById('HiddenField_FH_Candiate_Abbr').value = Candidate_Abbr_List;
        }
    }

    // 清除 歷史查詢 條件
    function LH_FH_Clear_Hisory_Filter() {
        document.getElementById('TextBox_LH_FH_Start').value = "";
        document.getElementById('TextBox_LH_FH_End').value = "";
        document.getElementById('TextBox_LH_FH_H_OPSEQ').value = "";
        document.getElementById('TextBox_LH_FH_H_EQP').value = "";
        document.getElementById('DropDownList_LH_FH_Start_Time').value = "07:30";
        document.getElementById('DropDownList_LH_FH_End_Time').value = "07:30";
    }

</script>
<script type="text/javascript">
    // 自動搜尋開關
    function LH_FH_CLP_Auto_Query_Switch(index_Check) {
        var Open_Or_Close = document.getElementById(index_Check).value;

        if (Open_Or_Close == "OFF") {
            document.getElementById(index_Check).value = "ON";

        } else {
            document.getElementById(index_Check).value = "OFF";
        }
    }

    function ECC_Auto_Query_Switch(index_Check) {
        var Open_Or_Close = document.getElementById(index_Check).value;

        if (Open_Or_Close == "OFF") {
            document.getElementById(index_Check).value = "ON";

        } else {
            document.getElementById(index_Check).value = "OFF";
        }
    }
</script>

<!-- Quit Sampling -->
<script type="text/javascript">

    // 最上方 總Chart 跟 總表 點擊篩選 事件
    // 響應下方候選清單的 Pool 切換 
    function JS_QS_HighChart_Main_Table_Selected(index_Lot_Id_List)
    {
        var QS_Pool_Table = document.getElementById('table_QS_Pool_Content');

        var index_Lot_Id_List_Show = index_Lot_Id_List.split("#").filter(x => x.trim());

        if (QS_Pool_Table.rows.length > 1 && index_Lot_Id_List_Show.length > 0)
        {
            // 先全部隱藏
            for (var r = 1; r < QS_Pool_Table.rows.length; r++)
            {
                document.getElementById(QS_Pool_Table.rows[r].id).style.display = "none";
            }

            // 顯示清單中的
            for (var t = 0; t < index_Lot_Id_List_Show.length; t++) {

                var index_Lot = index_Lot_Id_List_Show[t];

                document.getElementById('tr_QS_' + index_Lot).style.display = "";
            }
        }
    }

    // 先全部顯示
    function JS_QS_HighChart_Main_Table_Selected_All()
    {
        var QS_Pool_Table = document.getElementById('table_QS_Pool_Content');

        for (var r = 1; r < QS_Pool_Table.rows.length; r++) {
            document.getElementById(QS_Pool_Table.rows[r].id).style.display = "";
        }
    }

</script>
<script type="text/javascript">

    // 先用 JS 長出 Candidate 表格
    $(function () {

        // 取用 Pool 的標頭欄位
        var QS_Pool_Columns_InnerHTML = document.getElementById('tr_QS_Columns').innerHTML;

        var QS_Candidate_InnerHTML = document.getElementById('div_QS_Candidate').innerHTML;

        QS_Candidate_InnerHTML += "<table id=\"table_QS_Candidate\" class=\"table_fixed\" >";

        // 加入標頭
        QS_Candidate_InnerHTML += "<thead>" + QS_Pool_Columns_InnerHTML + "</thead>";

        document.getElementById('div_QS_Candidate').innerHTML = QS_Candidate_InnerHTML;
    });

    // IMG 按鈕新增 事件
    function QS_Add_To_Candidate_Click(index_lot_id) {
        var index_add_count;

        if (typeof (table_QS_Candidate) != "undefined") {
            index_add_count = parseInt(document.getElementById('table_QS_Candidate').rows.length);
        }
        else {
            index_add_count = 1;
        }

        var index_tr = document.getElementById("tr_QS_" + index_lot_id).innerHTML;

        // 替換 icon 
        index_tr = index_tr.replace("img/add.png", "img/cancel.png");

        // 替換 點選 事件 (ADD --> 刪除)
        index_tr = index_tr.replace("QS_Add_To_Candidate_Click('" + index_lot_id + "')", "QS_Remove_From_Candidate_Click('" + index_add_count + "')");

        var QS_Candidate_InnerHTML = document.getElementById('div_QS_Candidate').innerHTML;

        // 判斷是否已經存在
        if (QS_Candidate_InnerHTML.indexOf("tr_QS_" + index_lot_id) > -1) {
            alert('已加入候選清單');
        }
        else {
            QS_Candidate_InnerHTML = QS_Candidate_InnerHTML.replace("</tr>", "").replace("</tbody>", "").replace("</table>", "");
            QS_Candidate_InnerHTML += "<tr id='tr_QS_" + index_lot_id + "'>" + index_tr + "</tr></tbody></table>";
        }

        document.getElementById('div_QS_Candidate').innerHTML = QS_Candidate_InnerHTML;

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        QS_Refresh_Candidate_Remove_JS_index_Row();
    }

    // IMG 按鈕移除 事件
    function QS_Remove_From_Candidate_Click(index_row) {

        var index_Table = document.getElementById('table_QS_Candidate');

        // 刪除 該筆資料
        index_Table.deleteRow(parseInt(index_row));

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        QS_Refresh_Candidate_Remove_JS_index_Row();
    }

    // 更新 候選清單 裡面 移除按鈕對應的 列 數
    function QS_Refresh_Candidate_Remove_JS_index_Row() {
        var index_Table = document.getElementById('table_QS_Candidate');

        // 更新 第幾筆 資料
        for (var r = 1; r < index_Table.rows.length; r++) {

            var index_Row_InnerHTML = document.getElementById('table_QS_Candidate').rows[r].innerHTML;

            index_Row_InnerHTML = index_Row_InnerHTML.replace(/QS_Remove_From_Candidate_Click\('\d'\)/g, "QS_Remove_From_Candidate_Click('" + r + "')");

            document.getElementById('table_QS_Candidate').rows[r].innerHTML = index_Row_InnerHTML;
        }

        document.getElementById('lb_QS_Candidate_Count').innerText = index_Table.rows.length - 1;
    }
</script>
<script type="text/C#" runat="server" >
    protected void HiddenField_QS_Candiate_InnerHTML_ValueChanged(object sender, EventArgs e)
    {
        // 拿掉 傳入值 最後的時間亂數 --> 迫使 On Value Change 必定觸發 使用
        Call_Web_Service_Quit_Sampling(ConvertHTMLTablesToDataTable(HiddenField_QS_Candiate_InnerHTML.Value.Split(new string[] { "_@_" }, StringSplitOptions.None)[0]),HiddenField_QS_Comment.Value.Trim());
    }
</script>

<!-- Eqp Capability Change -->
<script type="text/javascript">
    function ECC_Query_By_Js(str_ROUTEID, str_OPSEQ, str_RECID)
    {
        document.getElementById('TextBox_ECC_ROUTEID').value = str_ROUTEID;

        document.getElementById('TextBox_ECC_OPSEQ').value = str_OPSEQ;

        document.getElementById('TextBox_ECC_RECID').value = str_RECID;

        document.getElementById('Button_ECC_Query').click();
    }

    // 2024_08_15 新增功能
    function ECC_MFG_PRI_Select_Change_To_Save_Event(select_element_id)
    {
        var case_sn = select_element_id.replace("ECC_MFG_PRI_", "");

        var update_value = document.getElementById(select_element_id).value;

        document.getElementById('HiddenField_MFG_PRI_Change_In_Stop_List').value = case_sn + "@" + update_value;

        // 主動觸發 Post Back
        __doPostBack('HiddenField_MFG_PRI_Change_In_Stop_List', document.getElementById('HiddenField_MFG_PRI_Change_In_Stop_List').value);
    }
</script>

<!-- Batch In/Out -->
<script type="text/C#" runat="server" >
    protected void HiddenField_BIO_Candiate_InnerHTML_ValueChanged(object sender, EventArgs e)
    {
        // 拿掉 傳入值 最後的時間亂數 --> 迫使 On Value Change 必定觸發 使用
        Call_Web_Service_Batch_In_Out(ConvertHTMLTablesToDataTable(HiddenField_BIO_Candiate_InnerHTML.Value.Split(new string[] { "_@_" }, StringSplitOptions.None)[0]),HiddenField_BIO_Comment.Value.Trim());
    }
</script>
<script type="text/javascript">
    // 先用 JS 長出 Candidate 表格
    $(function () {

        // 取用 Pool 的標頭欄位
        var BIO_Pool_Columns_InnerHTML = document.getElementById('tr_BIO_Columns').innerHTML;

        var BIO_Candidate_InnerHTML = document.getElementById('div_Batch_In_Out_Candidate').innerHTML;

        BIO_Candidate_InnerHTML += "<table id=\"table_BIO_Candidate\" class=\"table_fixed\" >";

        // 加入標頭
        BIO_Candidate_InnerHTML += "<thead>" + BIO_Pool_Columns_InnerHTML + "</thead>";

        document.getElementById('div_Batch_In_Out_Candidate').innerHTML = BIO_Candidate_InnerHTML;
    });

    // IMG 按鈕新增 事件
    function BIO_Add_To_Candidate_Click(index_lot_id) {
        var index_add_count;

        if (typeof (table_BIO_Candidate) != "undefined") {
            index_add_count = parseInt(document.getElementById('table_BIO_Candidate').rows.length);
        }
        else {
            index_add_count = 1;
        }

        var index_tr = document.getElementById("tr_BIO_" + index_lot_id).innerHTML;

        // 替換 icon 
        index_tr = index_tr.replace("img/add.png", "img/cancel.png");

        // 替換 點選 事件 (ADD --> 刪除)
        index_tr = index_tr.replace("BIO_Add_To_Candidate_Click('" + index_lot_id + "')", "Batch_In_Out_Remove_From_Candidate_Click('" + index_add_count + "')");

        var BIO_Candidate_InnerHTML = document.getElementById('div_Batch_In_Out_Candidate').innerHTML;

        // 判斷是否已經存在
        if (BIO_Candidate_InnerHTML.indexOf("tr_BIO_" + index_lot_id) > -1) {
            alert('已加入候選清單');
        }
        else {
            BIO_Candidate_InnerHTML = BIO_Candidate_InnerHTML.replace("</tr>", "").replace("</tbody>", "").replace("</table>", "");
            BIO_Candidate_InnerHTML += "<tr id='tr_BIO_" + index_lot_id + "'>" + index_tr + "</tr></tbody></table>";
        }

        document.getElementById('div_Batch_In_Out_Candidate').innerHTML = BIO_Candidate_InnerHTML;

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        Batch_In_Out_Refresh_Candidate_Remove_JS_index_Row();
    }

    // IMG 按鈕移除 事件
    function Batch_In_Out_Remove_From_Candidate_Click(index_row) {

        var index_Table = document.getElementById('table_BIO_Candidate');

        // 刪除 該筆資料
        index_Table.deleteRow(parseInt(index_row));

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        Batch_In_Out_Refresh_Candidate_Remove_JS_index_Row();
    }

    // 更新 候選清單 裡面 移除按鈕對應的 列 數
    function Batch_In_Out_Refresh_Candidate_Remove_JS_index_Row() {
        var index_Table = document.getElementById('table_BIO_Candidate');

        // 更新 第幾筆 資料
        for (var r = 1; r < index_Table.rows.length; r++) {

            var index_Row_InnerHTML = document.getElementById('table_BIO_Candidate').rows[r].innerHTML;

            index_Row_InnerHTML = index_Row_InnerHTML.replace(/Batch_In_Out_Remove_From_Candidate_Click\('\d'\)/g, "Batch_In_Out_Remove_From_Candidate_Click('" + r + "')");

            document.getElementById('table_BIO_Candidate').rows[r].innerHTML = index_Row_InnerHTML;
        }

        document.getElementById('lb_BIO_Candidate_Count').innerText = index_Table.rows.length - 1;
    }

    // 即時履歷自動更新 開啟或關閉
    function BIO_Real_Time_Auto_Refresh_On_Or_Off(On_Or_Not_Flag) {

        var Timer = $find('Timer_Auto_Refresh_BIO_Real_Time_His');

        if (On_Or_Not_Flag == "OFF") {
            document.getElementById('sp_BIO_Real_Time_His_On_Or_Off').innerHTML = "OFF";
            Timer._stopTimer();
        }
        else {
            document.getElementById('sp_BIO_Real_Time_His_On_Or_Off').innerHTML = "ON";
            Timer._startTimer();
        }
    }

    // 站點快速篩選事件
    function Batch_In_Out_Quick_Filter(Selected_OP_SQP)
    {
        var Select_Pool_List = document.getElementById('table_BIO_Pool_Content');

        Select_Pool_List = Select_Pool_List.getElementsByTagName("tbody")[0];

        if (Select_Pool_List.rows.length > 0)
        {
            for (var r = 0; r < Select_Pool_List.rows.length; r++)
            {
                if (Select_Pool_List.rows[r].getAttribute("name").indexOf(Selected_OP_SQP) < 0) {
                    Select_Pool_List.rows[r].style.display = "none";
                } else
                {
                    Select_Pool_List.rows[r].style.display = "";
                }
            }
        }
    }
</script>

<!-- Model Change -->
<script type="text/C#" runat="server" >
    protected void HiddenField_MC_Selected_Abbr_ValueChanged(object sender, EventArgs e)
    {
        if (HiddenField_MC_Selected_Abbr.Value.Replace("@", "").Length > 0)
        {
            // 更新 可選 ABBR 下拉式清單
            Update_Available_Abbr_List(HiddenField_MC_Selected_Abbr.Value, HiddenField_MC_Selected_Model.Value);
        }
    }

    protected void HiddenField_MC_Candiate_InnerHTML_ValueChanged(object sender, EventArgs e)
    {
        // 拿掉 傳入值 最後的時間亂數 --> 迫使 On Value Change 必定觸發 使用
        Call_Web_Service_Model_Change(ConvertHTMLTablesToDataTable(HiddenField_MC_Candiate_InnerHTML.Value.Split(new string[] { "_@_" }, StringSplitOptions.None)[0]), HiddenField_MC_Comment.Value.Trim(), HiddenField_MC_User_Selected_Abbr.Value);

        DropDownList_MC_Candidate_Abbr.Items.Clear();
    }
</script>
<script type="text/javascript">
    // 先用 JS 長出 Candidate 表格
    $(function () {

        // 取用 Pool 的標頭欄位
        var MC_Pool_Columns_InnerHTML = document.getElementById('tr_MC_Columns').innerHTML;

        var MC_Candidate_InnerHTML = document.getElementById('div_Model_Change_Candidate').innerHTML;

        MC_Candidate_InnerHTML += "<table id=\"table_MC_Candidate\" class=\"table_fixed\" >";

        // 加入標頭
        MC_Candidate_InnerHTML += "<thead>" + MC_Pool_Columns_InnerHTML + "</thead>";

        document.getElementById('div_Model_Change_Candidate').innerHTML = MC_Candidate_InnerHTML;
    });

    // IMG 按鈕新增 事件
    function MC_Add_To_Candidate_Click(index_id) {
        var index_add_count;

        if (typeof (table_MC_Candidate) != "undefined") {
            index_add_count = parseInt(document.getElementById('table_MC_Candidate').rows.length);
        }
        else {
            index_add_count = 1;
        }

        var index_tr = document.getElementById("tr_MC_" + index_id).innerHTML;

        // 替換 icon 
        index_tr = index_tr.replace("img/add.png", "img/cancel.png");

        // 替換 點選 事件 (ADD --> 刪除)
        index_tr = index_tr.replace("MC_Add_To_Candidate_Click('" + index_id + "')", "MC_Remove_From_Candidate_Click('" + index_add_count + "')");

        var MC_Candidate_InnerHTML = document.getElementById('div_Model_Change_Candidate').innerHTML;

        // 判斷是否已經存在
        if (MC_Candidate_InnerHTML.indexOf("tr_MC_" + index_id) > -1) {
            alert('已加入候選清單');
        }
        else {
            MC_Candidate_InnerHTML = MC_Candidate_InnerHTML.replace("</tr>", "").replace("</tbody>", "").replace("</table>", "");
            MC_Candidate_InnerHTML += "<tr id='tr_MC_" + index_id + "'>" + index_tr + "</tr></tbody></table>";
        }

        document.getElementById('div_Model_Change_Candidate').innerHTML = MC_Candidate_InnerHTML;

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        Model_Change_Refresh_Candidate_Remove_JS_index_Row();

        // 更新 候選 ABBR 值 觸發可篩選 ABBR
        Model_Change_Refresh_Candidate_List();
    }

    // IMG 按鈕移除 事件
    function MC_Remove_From_Candidate_Click(index_row) {

        var index_Table = document.getElementById('table_MC_Candidate');

        // 刪除 該筆資料
        index_Table.deleteRow(parseInt(index_row));

        // 更新 候選清單 裡面 移除按鈕對應的 列 數
        Model_Change_Refresh_Candidate_Remove_JS_index_Row();

        // 更新 候選 ABBR 值 觸發可篩選 ABBR
        Model_Change_Refresh_Candidate_List();
    }

    // 更新 候選清單 裡面 移除按鈕對應的 列 數
    function Model_Change_Refresh_Candidate_Remove_JS_index_Row() {
        var index_Table = document.getElementById('table_MC_Candidate');

        // 更新 第幾筆 資料
        for (var r = 1; r < index_Table.rows.length; r++) {

            var index_Row_InnerHTML = document.getElementById('table_MC_Candidate').rows[r].innerHTML;

            index_Row_InnerHTML = index_Row_InnerHTML.replace(/MC_Remove_From_Candidate_Click\('\d'\)/g, "MC_Remove_From_Candidate_Click('" + r + "')");

            document.getElementById('table_MC_Candidate').rows[r].innerHTML = index_Row_InnerHTML;
        }

        document.getElementById('lb_MC_Candidate_Count').innerText = index_Table.rows.length - 1;
    }

    // 更新 候選 ABBR 值 觸發可篩選 ABBR
    function Model_Change_Refresh_Candidate_List() {
        var candidate_Abbr_list = "";

        var candidate_Model_list = "";

        var candidate_table = document.getElementById('table_MC_Candidate');

        if (candidate_table.rows.length >= 2) {
            for (var i = 1; i < candidate_table.rows.length; i++) {

                candidate_Abbr_list += candidate_table.rows[i].cells[3].innerHTML + "@";

                candidate_Model_list += candidate_table.rows[i].cells[4].innerHTML + "@";
            }

            document.getElementById('HiddenField_MC_Selected_Abbr').value = candidate_Abbr_list;

            document.getElementById('HiddenField_MC_Selected_Model').value = candidate_Model_list;

            __doPostBack('HiddenField_MC_Selected_Abbr', ''); // 手動 Postback
        } else {
            document.getElementById('HiddenField_MC_Selected_Abbr').value = "";

            document.getElementById('HiddenField_MC_Selected_Model').value = "";

            document.getElementById('DropDownList_MC_Candidate_Abbr').innerHTML = null;
        }


    }

    // 開啟 Hold Info 資料列
    function Model_Change_Select_Pool_Hold_Info_Switch()
    {
        var group_list = document.getElementsByName('tr_MC_Hold_Info_Group');

        if (group_list.length > 0)
        {
            for (var r = 0; r < group_list.length; r++)
            {
                if (group_list[r].style.display == 'none') {
                    group_list[r].style.display = null;
                }
                else
                {
                    group_list[r].style.display = 'none';
                }
            }
        }
    }

    function EQP_Add_To_Candidate_Click(index_id) {
        try {
            console.log("[Debug] EQP_Add_To_Candidate_Click 被呼叫, index_id=", index_id);

            var candidateDiv = document.getElementById('div_EQP_Status_Candidate');
            var candidateTable = document.getElementById('table_EQP_Candidate');
            if (!candidateDiv) {
                console.error("[Debug] 找不到 Candidate Pool Div");
                return;
            }

            // 初始化 Candidate Pool Table
            if (!candidateTable) {
                var headerRow = document.getElementById('tr_EQP_Columns');
                if (!headerRow) {
                    console.warn("[Debug] 第一次找不到 tr_EQP_Columns，延遲 100ms 重試一次...");
                    setTimeout(function () {
                        var retryHeader = document.getElementById('tr_EQP_Columns');
                        if (!retryHeader) {
                            console.error("[Debug] 第二次仍找不到 tr_EQP_Columns，停止建立 Candidate Pool Table");
                            return;
                        }
                        console.log("[Debug] 第二次成功找到 tr_EQP_Columns");
                        candidateDiv.innerHTML =
                            "<table id=\"table_EQP_Candidate\" class=\"table_fixed\">" +
                            "<thead>" + retryHeader.innerHTML + "</thead><tbody></tbody></table>";
                    }, 100);
                    return;
                }

                candidateDiv.innerHTML =
                    "<table id=\"table_EQP_Candidate\" class=\"table_fixed\">" +
                    "<thead>" + headerRow.innerHTML + "</thead><tbody></tbody></table>";
                candidateTable = document.getElementById('table_EQP_Candidate');
                console.log("[Debug] Candidate Pool Table 已建立");
            }

            var candidateTbody = candidateTable.getElementsByTagName('tbody')[0];
            if (!candidateTbody) {
                console.error("[Debug] Candidate Pool 沒有 tbody");
                return;
            }

            // 來源列
            var sourceRowId = "tr_EQP_" + index_id;
            var sourceRow = document.getElementById(sourceRowId);
            console.log("[Debug] 嘗試取得來源列:", sourceRowId, "結果=", sourceRow);
            if (!sourceRow) {
                console.error("[Debug] 找不到來源列:", sourceRowId);
                return;
            }

            // 檢查是否已存在相同 EQP_ID
            var candidateRowId = "tr_EQP_" + index_id + "_candidate";
            if (document.getElementById(candidateRowId)) {
                console.warn("[Debug] 已存在於 Candidate Pool:", candidateRowId);
                return;
            }

            // 來源狀態
            var sourceStatus = sourceRow.cells[3] ? sourceRow.cells[3].innerText.trim().toUpperCase() : "";
            console.log("[Debug] 來源 Status =", sourceStatus);

            // ✅ 修正：取得選中的 Radio 按鈕值
            var radios = document.getElementsByName("Radio_EQP_NewStatus");
            var newStatus = "";
            for (var i = 0; i < radios.length; i++) {
                if (radios[i].checked && radios[i].value) {
                    newStatus = radios[i].value.trim().toUpperCase();
                    break;
                }
            }
            console.log("[Debug] 使用者選擇的新狀態 =", newStatus);

            // 防呆：沒有選擇新狀態
            if (!newStatus) {
                alert("請先選擇新狀態");
                console.warn("[Debug] 沒有選擇新狀態, 停止新增");
                return;
            }

            // 前端檢查：來源狀態與新狀態相同 → 跳警示
            if (sourceStatus !== "" && newStatus !== "" && sourceStatus === newStatus) {
                alert("設備 " + index_id + " 的新狀態與目前狀態相同 (" + sourceStatus + ")，請選擇不同的狀態");
                console.warn("[Debug] 偵測到相同狀態, 停止新增");
                return;
            }

            // 檢查 Candidate Pool 是否已有相同狀態
            for (var r = 0; r < candidateTbody.rows.length; r++) {
                var existingStatus = candidateTbody.rows[r].cells[3] ? candidateTbody.rows[r].cells[3].innerText.trim().toUpperCase() : "";
                console.log("[Debug] 比對 Status: 新=" + sourceStatus + ", 舊=" + existingStatus);
                if (existingStatus === sourceStatus && sourceStatus !== "") {
                    alert("已有相同狀態的設備 (" + sourceStatus + ")");
                    console.warn("[Debug] 偵測到相同 Status, 停止新增");
                    return;
                }
            }

            // 複製來源列 HTML
            var newInnerHTML = sourceRow.innerHTML;

            // icon 替換
            if (newInnerHTML.indexOf("img/add.png") > -1) {
                newInnerHTML = newInnerHTML.replace("img/add.png", "img/cancel.png");
                console.log("[Debug] icon 已替換為 cancel.png");
            }

            // onclick 替換
            var oldOnclick = "EQP_Add_To_Candidate_Click('" + index_id + "')";
            var newIndex = candidateTbody.rows.length + 1;
            var newOnclick = "EQP_Remove_From_Candidate_Click('" + newIndex + "')";
            if (newInnerHTML.indexOf(oldOnclick) > -1) {
                newInnerHTML = newInnerHTML.replace(oldOnclick, newOnclick);
                console.log("[Debug] onclick 已替換為 Remove");
            }

            // 建立 Candidate 新列
            var newRow = document.createElement("tr");
            newRow.id = candidateRowId;
            newRow.innerHTML = newInnerHTML;
            candidateTbody.appendChild(newRow);
            console.log("[Debug] 已新增 Candidate Row:", candidateRowId);

            // 刷新移除索引
            for (var r = 0; r < candidateTbody.rows.length; r++) {
                var html = candidateTbody.rows[r].innerHTML;
                var replaced = html.replace(/EQP_Remove_From_Candidate_Click\('\d+'\)/g,
                    "EQP_Remove_From_Candidate_Click('" + (r + 1) + "')");
                candidateTbody.rows[r].innerHTML = replaced;
            }
            console.log("[Debug] 移除索引已刷新");

            // 更新筆數 Label
            var countLabel = document.getElementById('Label_EQP_Candidate_Count');
            if (countLabel) {
                countLabel.innerText = candidateTbody.rows.length;
                console.log("[Debug] Candidate Pool 筆數更新:", candidateTbody.rows.length);
            }

            // 更新 HiddenField 並觸發 PostBack
            var hf = document.getElementById('HiddenField_EQP_Candidate_InnerHTML');
            if (!hf) {
                console.error("[Debug] 找不到 HiddenField_EQP_Candidate_InnerHTML");
                return;
            }
            var snapshotHtml = candidateDiv.innerHTML;
            hf.value = snapshotHtml + "_@_" + new Date().getTime();
            console.log("[Debug] HiddenField 已更新, 長度=", hf.value.length);

            if (typeof __doPostBack === "function") {
                __doPostBack('HiddenField_EQP_Candidate_InnerHTML', '');
                console.log("[Debug] 已觸發 __doPostBack");
            }

            console.log("[Debug] 已新增到 Candidate Pool:", candidateRowId, "Status=", sourceStatus);

        } catch (ex) {
            console.error("[Debug] EQP_Add_To_Candidate_Click 例外:", ex);
        }
    }






</script>


<!-- History -->
<script type="text/javascript">
    function History_Query_Click(dept) {

        var type = document.getElementById('DropDownList_HIS_TYPE').value;

        var start_time = document.getElementById('TextBox_HIS_Start').value;

        var end_time = document.getElementById('TextBox_HIS_End').value;

        var emp_id = document.getElementById('TextBox_HIS_EmpID').value;

        if (start_time == "" || end_time == "")
        {
            alert('請先輸入日期');
        }
        else
        {
            var start_time_dd = new Date(start_time);

            var end_time_dd = new Date(end_time);

            if (start_time_dd > end_time_dd)
            {
                alert('開始日期 大於 結束日期');
            }
            else
            {
                var request_string = "ST=" + start_time + "&" + "ET=" + end_time;

                if (emp_id != "")
                {
                    request_string += "&EID=" + emp_id;
                }

                if (dept != "")
                {
                    request_string += "&DEPT=" + dept;
                }

                if (type != "ALL")
                {
                    request_string += "&TYPE=" + type;
                }

                // 開啟 Loading 效果圖
                document.getElementById('div_HIS_Loading_Img').removeAttribute('style'); // 圓圈
                document.getElementById('UpdateProgress_Main').removeAttribute('style'); // 小馬

                // 重新載入 iframe_ByStage 網址
                document.getElementById('iframe_HIS').src = "Web_Service_History_Page.aspx?" + request_string;

                // 判斷 iframe_ByStage 載入狀態，完成後關閉 Loading 效果圖
                var iframe = document.getElementById('iframe_HIS');

                if (!iframe.attachEvent) {
                    iframe.onload = function () {
                        document.getElementById('div_HIS_Loading_Img').style.display = 'none'; // 圓圈
                        document.getElementById('UpdateProgress_Main').style.display = 'none'; // 小馬
                    };
                }
            }
        }
    }
</script>

<!-- Eqp Status Change --> <!-- 20251210新增 -->
<script type="text/C#" runat="server">
    // 當候選清單 HiddenField 值改變時觸發
    protected void HiddenField_EQP_Candidate_InnerHTML_ValueChanged(object sender, EventArgs e)
    {
        // 呼叫後端 Web Service，傳入候選清單 + 新狀態 + Comment
        Call_Web_Service_EQP_Status_Change(
            ConvertHTMLTablesToDataTable(
                HiddenField_EQP_Candidate_InnerHTML.Value.Split(new string[] { "_@_" }, StringSplitOptions.None)[0]
            ),
            Radio_EQP_NewStatus.SelectedValue,
            TextBox_EQP_Comment.Text.Trim()
        );

        // 清空候選清單筆數顯示（可選）
        Label_EQP_Candidate_Count.Text = "0";
    }
</script>
<script type="text/javascript">
    // 初始化候選清單表格
    // 初始化候選清單表格
    // 初始化候選清單表格
    //$(function () {
       // var EQP_Pool_Columns_InnerHTML = document.getElementById('tr_EQP_Columns').innerHTML;

     //   document.getElementById('div_EQP_Status_Candidate').innerHTML =
        //    "<table id=\"table_EQP_Candidate\" class=\"table_fixed\">" +
   //         "<thead>" + EQP_Pool_Columns_InnerHTML + "</thead><tbody></tbody></table>";
//});
    // 初始化候選清單表格
    $(function () {
        try {
            var headerRow = document.getElementById('tr_EQP_Columns');
            if (headerRow) {
                var EQP_Pool_Columns_InnerHTML = headerRow.innerHTML;
                var candidateDiv = document.getElementById('div_EQP_Status_Candidate');
                if (candidateDiv) {
                    candidateDiv.innerHTML =
                        "<table id=\"table_EQP_Candidate\" class=\"table_fixed\">" +
                        "<thead>" + EQP_Pool_Columns_InnerHTML + "</thead><tbody></tbody></table>";
                    console.log("[Debug] Candidate Pool 初始化成功");
                } else {
                    console.warn("[Debug] div_EQP_Status_Candidate not found");
                }
            } else {
                console.warn("[Debug] tr_EQP_Columns not found");
            }
        } catch (ex) {
            console.error("[Debug] 初始化候選清單表格失敗:", ex);
        }
    });


    //加入候選清單
    function EQP_Add_To_Candidate_Click(index_id) {
        try {
            console.log("[Debug] EQP_Add_To_Candidate_Click 被呼叫, index_id=", index_id);

            var candidateDiv = document.getElementById('div_EQP_Status_Candidate');
            var candidateTable = document.getElementById('table_EQP_Candidate');
            if (!candidateDiv) {
                console.error("[Debug] 找不到 Candidate Pool Div");
                return;
            }

            // 初始化 Candidate Pool Table
            if (!candidateTable) {
                var headerRow = document.getElementById('tr_EQP_Columns');
                if (!headerRow) {
                    console.warn("[Debug] 第一次找不到 tr_EQP_Columns，延遲 100ms 重試一次...");
                    setTimeout(function () {
                        var retryHeader = document.getElementById('tr_EQP_Columns');
                        if (!retryHeader) {
                            console.error("[Debug] 第二次仍找不到 tr_EQP_Columns，停止建立 Candidate Pool Table");
                            return;
                        }
                        console.log("[Debug] 第二次成功找到 tr_EQP_Columns");
                        candidateDiv.innerHTML =
                            "<table id=\"table_EQP_Candidate\" class=\"table_fixed\">" +
                            "<thead>" + retryHeader.innerHTML + "</thead><tbody></tbody></table>";
                    }, 100);
                    return;
                }

                candidateDiv.innerHTML =
                    "<table id=\"table_EQP_Candidate\" class=\"table_fixed\">" +
                    "<thead>" + headerRow.innerHTML + "</thead><tbody></tbody></table>";
                candidateTable = document.getElementById('table_EQP_Candidate');
                console.log("[Debug] Candidate Pool Table 已建立");
            }

            var candidateTbody = candidateTable.getElementsByTagName('tbody')[0];
            if (!candidateTbody) {
                console.error("[Debug] Candidate Pool 沒有 tbody");
                return;
            }

            // 來源列
            var sourceRowId = "tr_EQP_" + index_id;
            var sourceRow = document.getElementById(sourceRowId);
            console.log("[Debug] 嘗試取得來源列:", sourceRowId, "結果=", sourceRow);
            if (!sourceRow) {
                console.error("[Debug] 找不到來源列:", sourceRowId);
                return;
            }

            // 檢查是否已存在相同 EQP_ID
            var candidateRowId = "tr_EQP_" + index_id + "_candidate";
            if (document.getElementById(candidateRowId)) {
                console.warn("[Debug] 已存在於 Candidate Pool:", candidateRowId);
                return;
            }

            // 來源狀態
            var sourceStatus = sourceRow.cells[3] ? sourceRow.cells[3].innerText.trim().toUpperCase() : "";
            console.log("[Debug] 來源 Status =", sourceStatus);

            // 複製來源列 HTML
            var newInnerHTML = sourceRow.innerHTML;

            // icon 替換
            if (newInnerHTML.indexOf("img/add.png") > -1) {
                newInnerHTML = newInnerHTML.replace("img/add.png", "img/cancel.png");
                console.log("[Debug] icon 已替換為 cancel.png");
            }

            // onclick 替換
            var oldOnclick = "EQP_Add_To_Candidate_Click('" + index_id + "')";
            var newIndex = candidateTbody.rows.length + 1;
            var newOnclick = "EQP_Remove_From_Candidate_Click('" + newIndex + "')";
            if (newInnerHTML.indexOf(oldOnclick) > -1) {
                newInnerHTML = newInnerHTML.replace(oldOnclick, newOnclick);
                console.log("[Debug] onclick 已替換為 Remove");
            }

            // 建立 Candidate 新列
            var newRow = document.createElement("tr");
            newRow.id = candidateRowId;
            newRow.innerHTML = newInnerHTML;
            candidateTbody.appendChild(newRow);
            console.log("[Debug] 已新增 Candidate Row:", candidateRowId);

            // 刷新移除索引
            for (var r = 0; r < candidateTbody.rows.length; r++) {
                var html = candidateTbody.rows[r].innerHTML;
                var replaced = html.replace(/EQP_Remove_From_Candidate_Click\('\d+'\)/g,
                    "EQP_Remove_From_Candidate_Click('" + (r + 1) + "')");
                candidateTbody.rows[r].innerHTML = replaced;
            }
            console.log("[Debug] 移除索引已刷新");

            // 更新筆數 Label
            var countLabel = document.getElementById('Label_EQP_Candidate_Count');
            if (countLabel) {
                countLabel.innerText = candidateTbody.rows.length;
                console.log("[Debug] Candidate Pool 筆數更新:", candidateTbody.rows.length);
            }

            // 更新 HiddenField 並觸發 PostBack
            var hf = document.getElementById('HiddenField_EQP_Candidate_InnerHTML');
            if (!hf) {
                console.error("[Debug] 找不到 HiddenField_EQP_Candidate_InnerHTML");
                return;
            }
            var snapshotHtml = candidateDiv.innerHTML;
            hf.value = snapshotHtml + "_@_" + new Date().getTime();
            console.log("[Debug] HiddenField 已更新, 長度=", hf.value.length);

            if (typeof __doPostBack === "function") {
                __doPostBack('HiddenField_EQP_Candidate_InnerHTML', '');
                console.log("[Debug] 已觸發 __doPostBack");
            }

            console.log("[Debug] 已新增到 Candidate Pool:", candidateRowId, "Status=", sourceStatus);

        } catch (ex) {
            console.error("[Debug] EQP_Add_To_Candidate_Click 例外:", ex);
        }
    }

   
 
    // 移除候選清單
    function EQP_Remove_From_Candidate_Click(index_row) {
        var candidateTable = document.getElementById('table_EQP_Candidate').getElementsByTagName('tbody')[0];

        if (index_row <= candidateTable.rows.length) {
            candidateTable.deleteRow(parseInt(index_row) - 1);
        }

        EQP_Refresh_Candidate_Remove_JS_index_Row();
        EQP_Refresh_Candidate_List();
    }

    // 更新移除按鈕索引
    function EQP_Refresh_Candidate_Remove_JS_index_Row() {
        var candidateTable = document.getElementById('table_EQP_Candidate').getElementsByTagName('tbody')[0];

        for (var r = 0; r < candidateTable.rows.length; r++) {
            var index_Row_InnerHTML = candidateTable.rows[r].innerHTML;
            // 正則表達式改成更穩健，支援多位數
            index_Row_InnerHTML = index_Row_InnerHTML.replace(/EQP_Remove_From_Candidate_Click\('\d+'\)/g,
                "EQP_Remove_From_Candidate_Click('" + (r + 1) + "')");
            candidateTable.rows[r].innerHTML = index_Row_InnerHTML;
        }

        document.getElementById('Label_EQP_Candidate_Count').innerText = candidateTable.rows.length;
    }

    // 更新 HiddenField 值並觸發 PostBack
    function EQP_Refresh_Candidate_List() {
        var candidateTableDiv = document.getElementById('div_EQP_Status_Candidate');
        var candidateTable = document.getElementById('table_EQP_Candidate');

        if (candidateTable.rows.length >= 2) {
            // 存整個 Candidate Table HTML，加上亂數避免快取
            document.getElementById('HiddenField_EQP_Candidate_InnerHTML').value =
                candidateTableDiv.innerHTML + "_@_" + new Date().getTime();

            __doPostBack('HiddenField_EQP_Candidate_InnerHTML', '');
        } else {
            document.getElementById('HiddenField_EQP_Candidate_InnerHTML').value = "";
            document.getElementById('Label_EQP_Candidate_Count').innerText = "0";
        }
    }

    // 放在 Default.aspx 頁面底部或專用的 JS 檔案裡
    Sys.Application.add_load(function () {
        console.log("[Debug] DOM ready, tr_EQP_Columns =", document.getElementById('tr_EQP_Columns'));
    });


</script>

